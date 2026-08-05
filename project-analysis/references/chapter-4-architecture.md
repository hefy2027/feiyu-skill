# 章节 4：系统架构分析指南

> **⚠️ 工作流检查点 — 你正在执行 Step 2（加载本文件）。接下来必须严格执行：**
> 1. **Step 3**：按下方「调研动作清单」逐条执行 Glob/Read/Grep（不可跳过任何一条）
> 2. **Step 4**：基于调研结果写入本章内容（仅写 1 章）
> 3. **Step 5**：自检（短章节回读，长章节验证统计数据）
> 4. **Step 6**：如果是章节 7/8，通过 MCP 确认覆盖完整性
>
> ❌ 禁止：未执行 Step 3 就直接写入 | 用前面章节的记忆替代调研 | 合并多章写入

## 分析要点

1. **架构风格：** 单体、微服务、无服务器、事件驱动等
2. **分层结构：** 展示层、业务层、数据层、基础设施层
3. **数据流：** 请求处理流程、事件传播路径
4. **集成点：** 外部服务、API、消息队列、缓存

## 分析方法

- 识别入口点和路由配置
- 追踪依赖注入和模块组织
- 绘制 Mermaid 架构图

## 调研动作清单

1. `Read` 配置文件（按语言选择，见下方配置文件表）
2. `Glob` 项目分层目录（按语言选择，见下方分层目录表）
3. `Read` 启动/入口类，识别模块加载顺序
4. `Grep` 搜索外部服务调用（按语言选择，见下方搜索模式表）
5. `Grep` 搜索消息队列消费者（按语言选择，见下方搜索模式表）

## 多语言配置文件位置表

| 语言/框架 | 配置文件位置 | 关键字段 |
|-----------|-------------|---------|
| **Java/Spring** | `application.yml`, `application.properties`, `bootstrap.yml` | `spring.datasource`, `spring.redis`, `spring.rabbitmq`, `spring.cloud` |
| **Go** | `config.yaml`, `config.toml`, `.env`, `configs/` | `dsn`, `redis`, `kafka`, `nats` |
| **Python/Django** | `settings.py`, `settings/*.py` | `DATABASES`, `CACHES`, `CELERY_BROKER` |
| **Python/FastAPI** | `.env`, `config.py`, `core/config.py` | `DATABASE_URL`, `REDIS_URL`, `BROKER_URL` |
| **Node.js** | `.env`, `config/`, `src/config/` | `DATABASE_URL`, `REDIS_URL`, `AMQP_URL` |
| **.NET** | `appsettings.json`, `appsettings.*.json` | `ConnectionStrings`, `Redis`, `RabbitMQ` |
| **Rust** | `config.toml`, `.env`, `Rocket.toml` | `database`, `redis`, `amqp` |

## 多语言分层目录识别表

| 语言/框架 | 入口层 | 业务层 | 数据层 | 基础设施 |
|-----------|--------|--------|--------|---------|
| **Java/Spring** | `controller/` | `service/` | `repository/`, `mapper/`, `dao/` | `config/`, `infrastructure/` |
| **Go (Clean)** | `handler/`, `api/` | `service/`, `usecase/` | `repository/`, `store/` | `pkg/`, `internal/` |
| **Go (Standard)** | `cmd/`, `handler/` | `internal/service/` | `internal/repo/` | `pkg/` |
| **Python/Django** | `views.py` | `services/` | `models.py` | `utils/`, `core/` |
| **Python/FastAPI** | `routers/`, `endpoints/` | `services/` | `repositories/`, `crud/` | `core/`, `utils/` |
| **Node/NestJS** | `*.controller.ts` | `*.service.ts` | `*.repository.ts` | `*.module.ts` |
| **Node/Express** | `routes/` | `services/` | `models/`, `repositories/` | `middleware/`, `utils/` |
| **.NET** | `Controllers/` | `Services/` | `Repositories/`, `Data/` | `Infrastructure/` |
| **Rust** | `handlers/`, `routes/` | `services/` | `repositories/`, `db/` | `utils/`, `lib/` |

## 多语言外部调用搜索模式表

| 语言/框架 | HTTP 客户端搜索 | gRPC 搜索 | MQ 消费者搜索 |
|-----------|---------------|-----------|-------------|
| **Java/Spring** | `RestTemplate`, `WebClient`, `@FeignClient`, `HttpClient` | `@GrpcService`, `@GrpcClient`, `ManagedChannel` | `@RabbitListener`, `@KafkaListener`, `@JmsListener`, `@StreamListener` |
| **Go** | `http.NewRequest`, `http.Client`, `resty`, `req.` | `pb.Register`, `grpc.Dial`, `grpc.NewServer` | `amqp.Consume`, `kafka.NewReader`, `nats.Subscribe` |
| **Python** | `requests.`, `httpx.`, `aiohttp.ClientSession` | `grpc.insecure_channel`, `grpc.server` | `@celery.task`, `pika.`, `confluent_kafka.Consumer` |
| **Node.js** | `axios.`, `fetch(`, `got(`, `node-fetch` | `@grpc/grpc-js`, `grpc.Server` | `amqplib`, `kafkajs`, `bull`, `@nestjs/microservices` |
| **.NET** | `HttpClient`, `IHttpClientFactory`, `RestSharp` | `Grpc.Net.Client`, `GrpcChannel` | `[RabbitMq]`, `IConsumer`, `IHostedService`, `BackgroundService` |
| **Rust** | `reqwest::Client`, `hyper::Client` | `tonic::`, `prost::` | `lapin::`, `rdkafka::`, `async-nats` |
| **前端(Vue/React)** | `axios.`, `fetch(`, `useFetch`, `useRequest` | N/A | N/A（前端通常用 WebSocket/SSE） |

## 调研失败回退策略

| 情况 | 回退方案 |
|------|---------|
| 配置文件中使用环境变量占位无法获取真实值 | 查看 docker-compose.yml、k8s 配置中的环境变量定义 |
| 无法识别分层结构 | 从入口文件的 import 链追踪，逆向推断层级 |
| 外部服务调用搜索无结果 | 尝试搜索 URL/域名常量（`http://`, `https://`, `grpc://`） |

## Mermaid 架构图要求

- 使用 flowchart 或 graph 类型
- 分层展示：客户端层 → 网关层 → 服务层 → 数据层
- 标注通信协议（HTTP、gRPC、AMQP 等）
- 标注中间件（Redis、MQ、注册中心等）
