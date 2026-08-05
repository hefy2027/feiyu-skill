# 章节 12：关键发现与建议分析指南

> **⚠️ 工作流检查点 — 你正在执行 Step 2（加载本文件）。接下来必须严格执行：**
> 1. **Step 3**：按下方「调研动作清单」逐条执行（若章节 11 已收集部分数据可复用，但缺失项必须补充搜索）
> 2. **Step 4**：基于调研结果写入本章内容（仅写 1 章）
> 3. **Step 5**：自检 — 确认每个发现都有具体代码位置佐证（文件名+行号）
> 4. **Step 6**：无需 MCP 确认
>
> ❌ 禁止：泛泛而谈无代码证据 | 用前面章节的记忆替代调研 | 合并多章写入

## 分析要点

1. **架构优势：** 做得好的设计决策，用表格列出优势+代码体现
2. **技术债务：** 已知的、被有意推迟处理的技术问题（如遗留代码、缺失的抽象、过时依赖、未完成的重构、缺失的测试覆盖等）。与"代码问题"区别：技术债务是**系统性**的、需要**专项投入**才能解决的；代码问题是**局部**的、可快速修复的
3. **代码问题：** 代码中实际存在的问题，用表格标注严重程度和位置
4. **改进建议：** 按 P0/P1/P2 优先级分组，每条建议具体到"做什么"和"为什么"

## 分析方法

- 搜索敏感关键词（password、secret、token、TODO、FIXME、panic、os.Exit 等）
- 统计测试文件数量，评估测试覆盖率
- 检查错误处理模式是否一致
- 检查全局变量和单例使用情况
- 审查配置文件中是否有明文密码/密钥

## 调研动作清单

1. `Grep` 搜索 `TODO`、`FIXME`、`HACK`、`XXX`、`WARN`、`DEPRECATED` 等标记
2. `Grep` 搜索硬编码密码/密钥（`password`、`secret`、`api_key`、`token` 等）
3. `Glob` 测试文件（按语言选择，见下方测试文件表），统计数量
4. `Grep` 搜索异常处理反模式（按语言选择，见下方错误处理表）
5. 结合前面所有章节的发现，汇总优势和问题

## 多语言测试文件 Glob 表

| 语言/框架 | 测试文件 Glob | 测试框架关键字搜索 |
|-----------|-------------|-----------------|
| **Java** | `**/*Test.java`, `**/*Tests.java`, `**/*Spec.java`, `**/test/**/*.java` | `@Test`, `@SpringBootTest`, `@MockBean`, `assertThat` |
| **Go** | `**/*_test.go` | `func Test`, `func Benchmark`, `t.Run`, `assert.` |
| **Python** | `**/test_*.py`, `**/*_test.py`, `**/tests/*.py`, `**/tests.py` | `def test_`, `@pytest.fixture`, `unittest.TestCase`, `assert` |
| **TypeScript/JS** | `**/*.spec.{ts,js}`, `**/*.test.{ts,js}`, `**/__tests__/**` | `describe(`, `it(`, `test(`, `expect(`, `jest.mock` |
| **.NET/C#** | `**/*Tests.cs`, `**/*Test.cs`, `**/Tests/**/*.cs` | `[Fact]`, `[Theory]`, `[Test]`, `Assert.`, `Mock<` |
| **Rust** | `**/tests/*.rs`, 内联 `#[cfg(test)]` | `#[test]`, `#[cfg(test)]`, `assert!`, `assert_eq!` |
| **PHP** | `**/tests/**/*Test.php`, `**/*Test.php` | `function test`, `@test`, `$this->assert` |
| **Ruby** | `**/spec/**/*_spec.rb`, `**/test/**/*_test.rb` | `describe`, `it`, `expect(`, `assert_` |

## 多语言错误处理反模式搜索表

| 语言 | 吞异常/空处理 | 过宽异常捕获 | 危险操作 |
|------|-------------|-------------|---------|
| **Java** | `catch.*\\{\\s*\\}`, `catch.*\\{.*//.*\\}`, `e.printStackTrace()` | `catch (Exception e)`, `catch (Throwable t)` | `System.exit`, `Runtime.halt` |
| **Go** | `_ = err`, `if err != nil { return nil }` (无日志), 未检查 error 返回值 | N/A（Go 无异常） | `os.Exit`, `panic(` (非测试中), `log.Fatal` |
| **Python** | `except: pass`, `except Exception: pass`, `except:.*continue` | `except Exception`, `except BaseException` | `os._exit`, `sys.exit` (在库代码中) |
| **TypeScript/JS** | `catch {}`, `catch (e) {}`, `.catch(() => {})` | `catch (e: any)` | `process.exit`, `throw` 在回调中丢失 |
| **.NET** | `catch { }`, `catch (Exception) { }` | `catch (Exception ex)` 无区分 | `Environment.Exit`, `FailFast` |
| **Rust** | `.unwrap()` (大量使用), `let _ =`, `#[allow(unused)]` 抑制 | N/A（Rust 编译器强制处理） | `std::process::exit`, `panic!` (非测试) |

## 多语言安全问题搜索表

| 检查维度 | 搜索关键字 |
|---------|-----------|
| **硬编码凭证** | `password\s*=\s*"`, `secret\s*=\s*"`, `api_key\s*=\s*"`, `token\s*=\s*"[^{$]` |
| **SQL 注入风险** | 字符串拼接 SQL：`"SELECT.*" +`, `f"SELECT`, `fmt.Sprintf("SELECT`, `$"SELECT` |
| **不安全的反序列化** | `ObjectInputStream`, `pickle.loads`, `yaml.load(`（无 Loader）, `eval(`, `exec(` |
| **敏感信息日志** | `log.*password`, `log.*token`, `log.*secret`, `console.log.*credential` |
| **CORS 过宽** | `Access-Control-Allow-Origin: *`, `AllowAnyOrigin`, `cors({ origin: '*' })` |
| **依赖安全** | 检查是否有 `npm audit`/`pip audit`/`govulncheck` 集成 |

## 调研失败回退策略

| 情况 | 回退方案 |
|------|---------|
| 测试文件为零 | 这本身就是一个重要发现（P0 级建议），记录到改进建议中 |
| 无法确认安全问题是否为误报 | 标注为"疑似问题"并给出文件位置，让人工确认 |
| 项目规模大无法全量搜索 | 聚焦核心模块（章节 6 标识的关键文件），抽样检查 |

## 全面检查维度

- **代码质量：** 测试覆盖率、代码重复、错误处理一致性、命名规范
- **安全性：** 明文密码/密钥、输入校验、认证/授权漏洞、敏感信息泄露
- **可维护性：** 全局状态、耦合度、依赖注入方式、模块职责划分
- **可靠性：** 异常/崩溃处理、恢复机制、重试策略、数据一致性
- **性能：** N+1 查询、内存泄漏、并发控制、缓存使用
- **运维：** 日志质量、监控指标、部署复杂度、配置管理

## 重要提醒

这一章必须基于代码实际分析，而非泛泛而谈。每个发现都要有具体的代码位置佐证。
