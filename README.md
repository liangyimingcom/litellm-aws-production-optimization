# LiteLLM + AWS Bedrock 生产环境优化实战

> 基于真实生产故障，24 小时内将错误率从 1.94% 降至 0.46%。**最有效的单个改动不是升级规格，而是 ALB 路由算法从 `round_robin` → `least_outstanding_requests`——零停机、7 分钟见效、错误率 -81%。**

---

## 核心成果

| 指标 | 优化前 | 优化后 | 改善 |
|------|--------|--------|------|
| 总错误率 | 1.94% | 0.46% | **-76%** |
| 路由算法切换 7 分钟 | 2.38% | 0.45% | **-81%** |
| Task 替换频率 | 12+ 次/30min | 0 次/3.5h | **消除** |
| TRT p99 | 309s | 150-200s | **-45%** |
| 同规格 task p99 离散度 | 14.6× | 3.2× | **-78%** |

**峰值压力验证**（优化后完整工作日）：19,697 请求/天、2,243 req/h 峰值、28.7 GB 处理、CPU Max 51%、Bedrock 限流 0 次、16/16 全健康。

---

## 技术栈

```
Client → WAFv2 → ALB(Internal, least_outstanding_requests, idle_timeout=4000s)
           → ECS Fargate [Middleware:3000 + LiteLLM:4000] × N tasks
               → RDS PostgreSQL 15 (db.r7g.large, Multi-AZ)
               → ElastiCache Redis 7.1 (cache.r7g.large × 2, TLS+Auth)
               → Amazon Bedrock (us-east-1/2, us-west-2, 跨区域推理 profile)
```

---

## 15 条黄金法则

### 数据层

| # | 法则 | 关键配置 |
|---|------|----------|
| 1 | **RDS 默认小号挨不过 8 tasks** — `db.t3.micro` 仅 max_conn=87，8 task×9 连接=72 已占 83% | 生产起步 `db.r7g.large`(max_conn=680)；`database_connection_pool_limit: 10` |
| 9 | **凭据走 Secrets Manager，不走环境变量** — 环境变量会在 Console/CloudTrail/Terraform state 中全暴露 | TaskDef 用 `secrets[].valueFrom` 引用 Secret ARN |

### 负载均衡

| # | 法则 | 关键配置 |
|---|------|----------|
| 4 | **`round_robin` 是 LLM 场景最差路由算法** — LLM 请求 60-180s，RR 不感知 in-flight 数，把忙的 task 活活打死 | `least_outstanding_requests` + `anomaly_mitigation=on` + `slow_start=60s` |
| 5 | **ALB HC 默认 90s 容忍窗口太短** — 大 prompt 处理期间 HC flapping 15-25min 自愈，默认 90s 必误杀 | `interval=300s` + `unhealthy_threshold=10` → 容忍 50 min |
| 11 | **`slow_start=60s` 保护冷启动 task** — `least_outstanding` 会瞬间把 in-flight=0 的新 task 打满 | `slow_start.duration_seconds=60` |
| 13 | **`idle_timeout=4000s` 支撑 LLM 长流式** — 默认 60s 会切断正在生成的流式响应 | ALB attribute `idle_timeout.timeout_seconds=4000` |

### 健康检查

| # | 法则 | 关键配置 |
|---|------|----------|
| 2 | **健康检查不能串联依赖** — Liveness 只检"我活着"，不探后端。否则后端忙→前端被判死→连锁替换 | Middleware: `/health` 返回 alive（ALB 用）；`/readiness` 串联 LiteLLM（监控用） |
| 3 | **`CMD-SHELL exit 0` 是假健康检查** — ECS 永远认为容器健康，Prisma 连不上 DB 也不会被发现 | `curl -f http://localhost:4000/health/readiness \|\| exit 1` + `startPeriod=120s` |

### 网络

| # | 法则 | 关键配置 |
|---|------|----------|
| 7 | **Bedrock 调用必须走 VPC Interface Endpoint** — 单 NAT 走公网，大请求+streaming+跨区域=瞬时 TCP 失败，LiteLLM 误报为 401 | `com.amazonaws.us-east-1.bedrock-runtime` Interface Endpoint + private-dns |

### ECS 部署

| # | 法则 | 关键配置 |
|---|------|----------|
| 6 | **Circuit Breaker 必开** — `enable=false` 时失败部署无限重试，烧 Fargate 资源 | `deploymentCircuitBreaker: {enable: true, rollback: true}` |
| 10 | **"少 task + 大规格"优于"多 task + 小规格"** — 8×(2vCPU/4GB) 错误率 1.94%，2×(8vCPU/16GB) 仅 0.091%，差 21 倍 | 推荐 4×(4vCPU/8GB) 折中 |
| 12 | **`deregistration_delay` 匹配最长请求** — 流式请求可达 180s，默认 drain 300s 时若正好 task 替换就会 502 | 减少替换频率是根本（HC 已解决） |

### 应用配置

| # | 法则 | 关键配置 |
|---|------|----------|
| 8 | **`LITELLM_LOG=DEBUG` 绝不能进生产** — 完整 prompt 落日志=数据泄露，同时多吃 5-15% CPU | `LITELLM_LOG=INFO` |
| 14 | **`request_timeout` 设合理值** — 原值 4000s 等于永不超时，请求堆积 | `request_timeout: 600` + `num_retries: 2` + `allowed_fails: 3` + `cooldown_time: 60` |
| 15 | **启用 `enable_pre_call_check`** — 提前拒绝超出上下文窗口的请求，避免浪费 Bedrock 处理时间后返回 400 | `litellm_settings.enable_pre_call_check: true` |

---

## 关键错误的真相

| 表面错误码 | 直觉判断 | 实际根因 |
|-----------|----------|----------|
| HTTP 401 "Authentication Error" | IAM/API Key 问题 | **httpx.ConnectError 被 LiteLLM 误分类** — 单 NAT 大请求 TCP 失败 |
| HTTP 503 | 服务不可用 | **HC 端点串联后端** — LiteLLM 忙时 middleware 被判死亡 |
| HTTP 502 | 后端崩溃 | **Task drain 期切断 in-flight 流式连接** — 进程完全没死 |
| Task 替换 12+次/30min | 程序 bug | **RDS max_conn 耗尽** — 新 task 抢不到 DB 连接→HC 失败→循环 |

---

## 配置速查（生产推荐值）

### ALB Target Group

```bash
aws elbv2 modify-target-group-attributes \
  --target-group-arn $TG_ARN \
  --attributes \
    Key=load_balancing.algorithm.type,Value=least_outstanding_requests \
    Key=load_balancing.algorithm.anomaly_mitigation,Value=on \
    Key=slow_start.duration_seconds,Value=60 \
    Key=deregistration_delay.timeout_seconds,Value=300

aws elbv2 modify-target-group \
  --target-group-arn $TG_ARN \
  --health-check-interval-seconds 300 \
  --health-check-timeout-seconds 30 \
  --unhealthy-threshold-count 10 \
  --healthy-threshold-count 2
```

### LiteLLM config.yaml

```yaml
litellm_settings:
  request_timeout: 600
  num_retries: 2
  allowed_fails: 3
  cooldown_time: 60
  enable_pre_call_check: true
  cache:
    type: redis
    ttl: 3600

general_settings:
  database_connection_pool_limit: 10
  database_connection_timeout: 60
```

### ECS Task Definition 要点

```json
{
  "cpu": "4096",
  "memory": "8192",
  "containerDefinitions": [{
    "name": "LiteLLMContainer",
    "environment": [
      {"name": "LITELLM_LOG", "value": "INFO"}
    ],
    "secrets": [
      {"name": "REDIS_PASSWORD", "valueFrom": "arn:aws:secretsmanager:..."}
    ],
    "healthCheck": {
      "command": ["CMD-SHELL", "curl -f http://localhost:4000/health/readiness || exit 1"],
      "interval": 30,
      "timeout": 10,
      "retries": 5,
      "startPeriod": 120
    }
  }]
}
```

### Bedrock VPC Endpoint

```bash
aws ec2 create-vpc-endpoint \
  --vpc-id $VPC_ID \
  --service-name com.amazonaws.us-east-1.bedrock-runtime \
  --vpc-endpoint-type Interface \
  --subnet-ids $SUBNET_1 $SUBNET_2 \
  --security-group-ids $SG_ID \
  --private-dns-enabled
```

---

## 优化效果数据

### 路由算法切换前后（同规格 8 task，同镜像）

| 维度 | round_robin | least_outstanding | 变化 |
|------|-------------|-------------------|------|
| 总错误率 | 2.38% | 0.45% | **-81%** |
| p99 最大/最小 | 14.6× | 3.2× | 离散度 -78% |
| 单 API 调用 | 零停机 | — | 即时可逆 |

### 数据层升级前后

| 组件 | 前 | 后 | 收益 |
|------|-----|-----|------|
| RDS | db.t3.micro (max_conn=87, 83%占用) | db.r7g.large (max_conn=680, 8%占用) | 连接数 7.8× |
| Redis | cache.t3.micro (0.5GB) | cache.r7g.large (13GB) | 容量 26× |
| ECS | 8×(2vCPU/4GB) 错误率 1.94% | 2×(8vCPU/16GB) 错误率 0.091% | 错误率 -95% |

### 峰值压力画像（优化后工作日验证）

| 维度 | 值 |
|------|-----|
| 总请求 | 19,697 |
| 峰值 | 2,243 req/h (14:06) |
| 平均 | ~13.7 req/min |
| 模型分布 | Sonnet 4 85%+ |
| 最大单请求 | 4.8 MB (200K+ tokens) |
| CPU Max | 51% (之前同负载 86.7%) |
| 502 | 62 (全部来自客户端主动断连，非服务端错误) |
| Bedrock 429 | 0 |
| Task 替换 | 0 |

---

## 仍未根治的问题

| 问题 | 当前缓解 | 根治方案 | 优先级 |
|------|----------|----------|--------|
| Prisma Client 全局未初始化 | Master Key 可绕过认证 | 排查 DB 连接+加容器 readiness check | P0 |
| HC 端点串联 LiteLLM | interval=300s 容忍 50min | 拆分 liveness/readiness 端点 | P0 |
| 单 NAT Gateway | 暂无 | 双 AZ NAT + Bedrock VPCe | P1 |
| 容器 HC `exit 0` | 靠 ALB TG 反馈 | 改真实 curl 检查 | P1 |
| `LITELLM_LOG=DEBUG` | 暂无 | 改 INFO + 清理历史日志 | P0 |

---

## 参考资源

- [AWS Solutions Library — Multi-Provider Generative AI Gateway](https://github.com/aws-solutions-library-samples/guidance-for-multi-provider-generative-ai-gateway-on-aws)
- [LiteLLM 官方文档](https://docs.litellm.ai/)
- [Amazon Bedrock 开发者指南](https://docs.aws.amazon.com/bedrock/)

---

## License

MIT — See [LICENSE](./LICENSE).

> ⚠️ 所有 AWS 资源 ID、IP 地址、密码等均已脱敏，不包含任何真实生产环境信息。
