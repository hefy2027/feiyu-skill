# 章节 11：企业级能力评估分析指南

> **⚠️ 工作流检查点 — 你正在执行 Step 2（加载本文件）。接下来必须严格执行：**
> 1. **Step 3**：按下方「调研动作清单」逐条执行 Grep 搜索（不可跳过任何一条）
> 2. **Step 3+**：同时收集章节 12 需要的安全/质量数据（TODO/密码/测试文件），减少重复搜索
> 3. **Step 4**：基于调研结果写入本章内容（仅写 1 章）
> 4. **Step 5**：自检（验证各维度评估是否都有代码证据支撑）
>
> ❌ 禁止：未执行 Step 3 就直接写入 | 用前面章节的记忆替代调研 | 合并多章写入

## 评估维度

| 维度 | 评估要点 |
|------|----------|
| **可扩展性** | 水平扩展、负载均衡、数据库扩展 |
| **可靠性** | 容错、降级、恢复机制 |
| **安全性** | 认证、授权、加密、审计 |
| **可观测性** | 日志、监控、追踪、告警 |
| **合规性** | 数据保护、隐私法规 |

## 状态标识

- ✅ 完全支持
- ⚠️ 部分支持/需要配置
- ❌ 不支持
- 🔧 可扩展/可实现

## 分析方法

- 检查应用层是否有内存状态（如全局变量、缓存）影响多节点部署
- 检查文件存储是否依赖本地磁盘
- 审查认证机制（有状态 session vs 无状态 token）
- 检查健康检查端点和优雅关停实现
- 搜索加密、审计日志、限流相关代码

## 调研动作清单

1. `Grep` 搜索事务/锁/重试机制（按语言选择，见下方搜索模式表）
2. `Grep` 搜索可观测性（日志/监控/追踪）
3. `Grep` 搜索安全相关（认证、加密、审计日志）
4. `Read` 部署配置文件（Dockerfile、k8s yaml、docker-compose、Helm 等）
5. `Grep` 搜索限流、降级、熔断相关代码

## 多语言企业级能力搜索模式表

### 事务与数据一致性

| 语言/框架 | 事务管理 | 分布式锁 | 重试机制 |
|-----------|---------|---------|---------|
| **Java/Spring** | `@Transactional`, `TransactionTemplate`, `@GlobalTransactional`(Seata) | `RedissonLock`, `@Lock`, `Curator`, `ZookeeperLock` | `@Retryable`, `RetryTemplate`, `Resilience4j Retry` |
| **Go** | `tx.Begin`, `tx.Commit`, `tx.Rollback`, `WithTx` | `redsync.New`, `redis.SetNX`, `etcd.Lock` | `retry.Do`, `backoff.Retry`, `cenkalti/backoff` |
| **Python** | `@atomic`, `transaction.atomic`, `session.begin` | `redis_lock`, `pottery.Redlock`, `filelock` | `@retry`, `tenacity.retry`, `backoff.on_exception` |
| **Node.js** | `prisma.$transaction`, `knex.transaction`, `sequelize.transaction` | `redlock`, `ioredis lock`, `bullmq` | `async-retry`, `p-retry`, `@nestjs/bull` |
| **.NET** | `[Transaction]`, `BeginTransaction`, `TransactionScope` | `DistributedLock`, `RedLock.net` | `Polly.Retry`, `[Retry]` |
| **Rust** | `sqlx::Transaction`, `diesel::Connection::transaction` | `redis SETNX`, `tokio::sync::Mutex` | `tokio-retry`, `backoff` |

### 可观测性（日志/监控/追踪）

| 语言/框架 | 日志框架 | 监控/指标 | 分布式追踪 |
|-----------|---------|---------|-----------|
| **Java/Spring** | `SLF4J`, `Logback`, `Log4j2`, `MDC` | `spring-boot-actuator`, `micrometer`, `prometheus` | `spring-cloud-sleuth`, `opentelemetry-java`, `zipkin` |
| **Go** | `log/slog`, `zap`, `logrus`, `zerolog` | `prometheus/client_golang`, `expvar` | `opentelemetry-go`, `jaeger-client-go` |
| **Python** | `logging`, `structlog`, `loguru` | `prometheus_client`, `django-prometheus` | `opentelemetry-python`, `ddtrace` |
| **Node.js** | `winston`, `pino`, `bunyan` | `prom-client`, `@nestjs/terminus` | `@opentelemetry/sdk-node`, `dd-trace` |
| **.NET** | `ILogger<T>`, `Serilog`, `NLog` | `prometheus-net`, `App.Metrics` | `OpenTelemetry.NET`, `Jaeger` |
| **Rust** | `tracing`, `log`, `env_logger` | `prometheus`, `metrics` | `opentelemetry`, `tracing-opentelemetry` |

### 限流/降级/熔断

| 语言/框架 | 限流 | 熔断/降级 | 健康检查 |
|-----------|------|---------|---------|
| **Java/Spring** | `Sentinel`, `Bucket4j`, `RateLimiter`(Guava) | `Resilience4j CircuitBreaker`, `Hystrix`, `Sentinel DegradeRule` | `/actuator/health`, `HealthIndicator` |
| **Go** | `golang.org/x/time/rate`, `uber-go/ratelimit`, `tollbooth` | `sony/gobreaker`, `hystrix-go`, `afex/hystrix-go` | `/health`, `/ready`, `healthcheck` |
| **Python** | `django-ratelimit`, `flask-limiter`, `slowapi` | `pybreaker`, `circuitbreaker` | `/health`, `django-health-check` |
| **Node.js** | `express-rate-limit`, `@nestjs/throttler`, `rate-limiter-flexible` | `opossum`, `cockatiel`, `brakes` | `@nestjs/terminus`, `/health` |
| **.NET** | `AspNetCoreRateLimit`, `System.Threading.RateLimiting` | `Polly.CircuitBreaker`, `Steeltoe` | `IHealthCheck`, `/health` |
| **Rust** | `governor`, `tower::limit` | `failsafe-rs`, `recloser` | `actix-web healthcheck` |

## 调研失败回退策略

| 情况 | 回退方案 |
|------|---------|
| 搜索企业级组件无结果 | 可能是轻量级项目，直接评为 ❌/⚠️ 并建议引入 |
| 无法确认是否有监控 | 检查 docker-compose 中是否有 prometheus/grafana/jaeger 等服务 |
| 部署配置不在代码仓库 | 在报告中注明"部署配置可能由运维团队独立管理" |

## 何时跳过

非企业级项目或个人项目（但如果用户明确要求评估，即使简单项目也应执行，给出差距分析）
