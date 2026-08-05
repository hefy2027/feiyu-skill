# 章节 5：设计模式与编码约定分析指南

> **⚠️ 工作流检查点 — 你正在执行 Step 2（加载本文件）。接下来必须严格执行：**
> 1. **Step 3**：按下方「调研动作清单」逐条执行 Glob/Read/Grep（不可跳过任何一条）
> 2. **Step 4**：基于调研结果写入本章内容（仅写 1 章）
> 3. **Step 5**：自检（短章节回读，长章节验证统计数据）
> 4. **Step 6**：如果是章节 7/8，通过 MCP 确认覆盖完整性
>
> ❌ 禁止：未执行 Step 3 就直接写入 | 用前面章节的记忆替代调研 | 合并多章写入

## 分析要点

1. **架构模式：** MVC、分层架构、策略模式等
2. **编码约定：** 命名规则、错误处理、日志规范
3. **项目特有模式：** 独特的代码模式和使用场景

## 分析方法

- 从目录结构和文件命名推断架构模式
- 检查接口/抽象类定义发现设计模式（策略、工厂、观察者等）
- 对比多个同类文件总结编码约定和命名规范
- 查找代码中的配置/选项模式（如函数式选项、Builder 模式等）

## 调研动作清单

1. `Grep` 搜索抽象层定义（按语言选择，见下方搜索模式表）
2. `Grep` 搜索分层注解/装饰器（按语言选择）
3. `Grep` 搜索设计模式关键词：`Strategy`、`Factory`、`Builder`、`Observer`、`Template`、`Adapter`、`Facade`
4. `Read` 2-3 个典型业务文件，总结编码约定（命名、异常处理、日志格式）
5. `Grep` 搜索自定义注解/装饰器/trait，识别项目特有模式

## 多语言抽象层与设计模式搜索表

| 语言/框架 | 抽象层搜索 | 分层注解/标记搜索 | 自定义扩展点搜索 |
|-----------|-----------|-----------------|----------------|
| **Java/Spring** | `interface`, `abstract class`, `implements`, `extends` | `@Service`, `@Repository`, `@Component`, `@Configuration` | `@interface`（自定义注解） |
| **Go** | `type.*interface`, `func.*interface` | N/A（Go 无注解，查 struct 嵌套和 interface 组合） | `type.*Handler`, `type.*Middleware` |
| **Python** | `class.*ABC`, `@abstractmethod`, `Protocol` | `@service`, `@inject`, `@dataclass` | `def __init_subclass__`, 自定义 decorator |
| **TypeScript/Node** | `interface`, `abstract class`, `implements` | `@Injectable`, `@Controller`, `@Module`（NestJS） | 自定义 decorator（`function xxx(): ClassDecorator`） |
| **.NET/C#** | `interface I`, `abstract class`, `: I` | `[Service]`, `[Repository]`, `[ApiController]` | 自定义 Attribute（`class.*Attribute`） |
| **Rust** | `trait`, `impl.*for`, `dyn` | N/A（Rust 无注解，查 trait impl 和 derive macro） | `#[derive(`, `proc_macro` |
| **PHP** | `interface`, `abstract class`, `implements` | N/A（或 Laravel `#[Attribute]`） | 自定义 Facade、ServiceProvider |

## 多语言编码约定识别要点

| 语言 | 命名规范检查 | 错误处理模式 | 日志规范 |
|------|-------------|-------------|---------|
| **Java** | camelCase 方法, PascalCase 类, UPPER_CASE 常量 | try-catch, 自定义 BusinessException, @ControllerAdvice | SLF4J/Logback, MDC |
| **Go** | camelCase 私有, PascalCase 导出, 缩写全大写 | `if err != nil`, 自定义 error type, `errors.Wrap` | `log/slog`, `zap`, `logrus` |
| **Python** | snake_case 函数/变量, PascalCase 类 | try-except, 自定义 Exception 层级, `raise from` | `logging`, `structlog`, `loguru` |
| **TypeScript** | camelCase 函数/变量, PascalCase 类/接口/type | try-catch, Result/Either 模式, NestJS ExceptionFilter | `winston`, `pino`, `console` |
| **.NET** | PascalCase 方法/属性, _camelCase 私有字段 | try-catch, Result pattern, Middleware exception | `ILogger<T>`, `Serilog` |
| **Rust** | snake_case 函数/变量, PascalCase 类型/trait | `Result<T, E>`, `?` 操作符, `thiserror`, `anyhow` | `tracing`, `log`, `env_logger` |

## 调研失败回退策略

| 情况 | 回退方案 |
|------|---------|
| 搜索设计模式关键词无结果 | 从目录名和文件命名推断（如 `factory/`、`strategy/`、`adapter/` 目录） |
| 无法识别分层注解 | 从 import/use 语句和目录结构推断层级职责 |
| 项目使用函数式而非 OOP | 关注高阶函数、组合模式、管道模式等函数式设计模式 |

## 何时跳过

简单项目或脚本项目
