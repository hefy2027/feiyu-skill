# 附录分析指南

> **⚠️ 工作流检查点 — 你正在执行 Step 2（加载本文件）。接下来必须严格执行：**
> 1. **Step 3**：按下方「调研动作清单」逐条执行 Glob/Read/Grep（不可跳过任何一条）
> 2. **Step 4**：基于调研结果写入附录内容（仅写 1 章）
> 3. **Step 5**：自检（验证版本号/命令是否准确）
>
> ❌ 禁止：未执行 Step 3 就直接写入 | 用前面章节的记忆替代调研 | 合并多章写入

## 分析要点

1. **环境变量清单：** 从配置文件中提取所有环境变量（名称、说明、默认值、是否必填）
2. **常用命令：** 开发、构建、测试、部署等常用 CLI 命令
3. **参考文档：** 项目使用的核心技术官方文档链接

## 调研动作清单

1. `Grep` 搜索环境变量引用（按语言选择，见下方搜索模式表）
2. `Read` 构建/脚本文件（按语言选择，见下方命令来源表）
3. `Read` `.env.example` / `.env.template`（如有），提取完整变量清单
4. `Read` Docker/CI 配置文件，补充运行时环境变量
5. 汇总项目使用的核心技术，列出官方文档链接

## 多语言环境变量搜索模式表

| 语言/框架 | 环境变量引用搜索 | 配置文件位置 |
|-----------|----------------|-------------|
| **Java/Spring** | `${...}`, `@Value("${...}")`, `System.getenv` | `application.yml`, `application.properties`, `bootstrap.yml` |
| **Go** | `os.Getenv`, `os.LookupEnv`, `viper.GetString`, `envconfig` | `config.yaml`, `.env` |
| **Python** | `os.environ`, `os.getenv`, `environ.get`, `config(`, `Settings` (pydantic) | `settings.py`, `.env`, `config.py` |
| **Node.js** | `process.env.`, `env.`, `@Env()` (NestJS ConfigModule) | `.env`, `.env.*`, `config/` |
| **.NET** | `Environment.GetEnvironmentVariable`, `IConfiguration[""]`, `builder.Configuration` | `appsettings.json`, `launchSettings.json` |
| **Rust** | `std::env::var`, `dotenv`, `config::Environment` | `.env`, `config.toml` |
| **PHP** | `env(`, `getenv(`, `$_ENV[` | `.env`, `config/*.php` |
| **Ruby** | `ENV[`, `ENV.fetch` | `.env`, `config/` |

## 多语言常用命令来源表

| 语言/框架 | 命令定义文件 | 常见命令分类 |
|-----------|-------------|-------------|
| **Java/Maven** | `pom.xml`（plugins）, `Makefile` | `mvn clean package`, `mvn spring-boot:run`, `mvn test` |
| **Java/Gradle** | `build.gradle`（tasks）, `Makefile` | `./gradlew bootRun`, `./gradlew build`, `./gradlew test` |
| **Go** | `Makefile`, `Taskfile.yml`, `Justfile` | `go run`, `go build`, `go test ./...`, `go generate` |
| **Python** | `Makefile`, `pyproject.toml [scripts]`, `tox.ini` | `python manage.py runserver`, `pytest`, `pip install -e .` |
| **Node.js** | `package.json` → `"scripts"` | `npm run dev`, `npm run build`, `npm test`, `npm run lint` |
| **.NET** | `.csproj` targets, `Makefile` | `dotnet run`, `dotnet build`, `dotnet test`, `dotnet publish` |
| **Rust** | `Makefile`, `Justfile`, `Cargo.toml` | `cargo run`, `cargo build --release`, `cargo test`, `cargo clippy` |
| **Docker** | `Dockerfile`, `docker-compose.yml` | `docker build`, `docker-compose up`, `docker-compose exec` |
| **Kubernetes** | `k8s/*.yaml`, `helm/` | `kubectl apply`, `helm install`, `helm upgrade` |
| **前端 (Vue/React)** | `package.json` → `"scripts"` | `npm run dev`, `npm run build`, `npm run preview` |

## 附录 B 常用命令输出规范

按以下分类组织命令输出：

```
# 环境准备
[安装依赖、初始化数据库等]

# 本地开发
[启动开发服务器、热重载等]

# 构建
[编译、打包等]

# 测试
[单元测试、集成测试、E2E 测试等]

# 代码质量
[Lint、格式化、类型检查等]

# 部署
[Docker 构建、K8s 部署、CI/CD 触发等]
```

## 调研失败回退策略

| 情况 | 回退方案 |
|------|---------|
| 无 .env.example 且配置文件中环境变量用法不明 | 从 Dockerfile/docker-compose 的 ENV/environment 字段提取 |
| 无 Makefile/scripts 定义 | 从 CI/CD 配置（.github/workflows、.gitlab-ci.yml）反推本地命令 |
| 项目文档为空 | 只列出依赖管理文件中可推断的命令（如 package.json scripts） |

## 何时跳过

环境变量少于 3 个且无特殊部署要求的项目
