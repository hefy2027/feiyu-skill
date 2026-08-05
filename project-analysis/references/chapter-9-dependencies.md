# 章节 9：模块依赖关系分析指南

> **⚠️ 工作流检查点 — 你正在执行 Step 2（加载本文件）。接下来必须严格执行：**
> 1. **Step 3**：按下方「调研动作清单」逐条执行 Glob/Read/Grep（不可跳过任何一条）
> 2. **Step 4**：基于调研结果写入本章内容（仅写 1 章）
> 3. **Step 5**：自检（短章节回读，长章节验证统计数据）
> 4. **Step 6**：如果是章节 7/8，通过 MCP 确认覆盖完整性
>
> ❌ 禁止：未执行 Step 3 就直接写入 | 用前面章节的记忆替代调研 | 合并多章写入

## 分析要点

1. **按端分层分析：** 有多端（前端/后端/移动端等）的项目需逐端画依赖图；纯后端项目只需画后端
2. **后端依赖图：** 模块间的调用关系和分层结构
3. **前端依赖图（若有）：** 页面/组件的依赖关系（API 调用、状态管理、共享组件等）
4. **核心模块：** 被广泛依赖的模块（如后端公共服务模块、前端共享组件和状态管理等）
5. **循环依赖：** 是否存在循环依赖

## 分析方法

- 从依赖注入/初始化代码追踪模块间的构造函数参数和引用关系
- 分析 import 语句确认模块间的实际调用方向
- 识别哪些模块被最多模块引用（核心模块）
- 检查是否存在 A→B→A 的循环引用

## 调研动作清单

1. `Read` 多模块配置文件（按语言选择，见下方模块系统表）
2. `Grep` 搜索跨模块 import/引用
3. `Read` 依赖注入配置或模块注册文件
4. 绘制 Mermaid flowchart 展示模块间调用方向
5. 检查是否存在循环依赖

## 多语言模块系统识别表

| 语言/框架 | 模块定义文件 | 模块间依赖识别方式 | 循环依赖检测方法 |
|-----------|-------------|-------------------|----------------|
| **Java/Maven** | `pom.xml`（`<modules>` + `<dependencies>`） | 子模块 pom 中的 `<dependency>` 引用其他子模块 | 检查 A→B 和 B→A 的 `<dependency>` |
| **Java/Gradle** | `settings.gradle`, `build.gradle`（`dependencies { project(':xxx') }`） | `implementation project(':module')` | 同上 |
| **Go** | `go.mod`（replace 指令）, 各 `internal/` 子包 | `import "project/internal/xxx"` 在其他包中出现 | 用 `go vet` 或追踪 import 链 |
| **Python/Monorepo** | `pyproject.toml`, `setup.py`, `requirements.txt` | `from module_a import` 在 module_b 中出现 | 追踪 import 链（Python 允许运行时循环但应避免） |
| **Node/Monorepo** | `package.json`（`workspaces`）, `pnpm-workspace.yaml`, `lerna.json` | `"@scope/pkg": "workspace:*"` | 检查 workspace 包间的相互依赖 |
| **Node/NestJS** | 各 `*.module.ts`（`imports: [...]`） | Module A 的 `imports` 包含 Module B | `forwardRef` 使用处即循环依赖标记 |
| **.NET** | `*.sln`（Solution）, `*.csproj`（`<ProjectReference>`） | `<ProjectReference Include="..\\Other\\Other.csproj">` | 检查双向 ProjectReference |
| **Rust** | `Cargo.toml`（`[workspace]`）, 各 crate 的 `Cargo.toml` | `path = "../other-crate"` 或 workspace 内依赖 | `cargo tree` 可检测 |

## 前端项目依赖关系分析

前端项目的模块依赖重点不同于后端：

| 维度 | 分析方式 | 搜索方法 |
|------|---------|---------|
| **页面→API 层** | 页面组件引用了哪些 API 模块 | `Grep: import.*from.*api/`, `import.*from.*services/` |
| **页面→状态管理** | 页面引用了哪些 Store/Context | `Grep: useStore`, `useSelector`, `useContext`, `mapState` |
| **组件→共享组件** | 业务组件引用了哪些共享组件 | `Grep: import.*from.*components/common`, `import.*from.*@/components` |
| **API→类型定义** | API 模块引用的类型/接口 | `Grep: import.*type.*from`, `import.*interface.*from` |
| **核心模块识别** | 被引用次数最多的文件 | 统计每个文件被 import 的次数 |

## 调研失败回退策略

| 情况 | 回退方案 |
|------|---------|
| 项目非标准多模块结构 | 从入口文件追踪顶层 import，手动建立依赖图 |
| 单模块但内部复杂 | 分析包/目录级别的内部依赖关系（如 service 依赖 repository） |
| 微服务项目跨仓库 | 从 API 网关配置或 docker-compose 中识别服务间调用关系 |

## 何时跳过

简单项目或单模块项目（但即使单模块，若内部分层复杂度高也可保留）
