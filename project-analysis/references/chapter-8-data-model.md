# 章节 8：数据模型与实体关系分析指南

> **⚠️ 工作流检查点 — 你正在执行 Step 2（加载本文件）。接下来必须严格执行：**
> 1. **Step 3**：**必须先**尝试数据库直连（方式一）。**只有在连接失败后**才按序回退：方式二（DDL）→ 方式三（ORM）→ 方式四（迁移文件）
> 2. **Step 4**：基于获取的表结构，按业务域分组绘制 ER 图，写入本章（仅写 1 章）
> 3. **Step 5**：自检 — 本章为复杂章节，必须执行专项自检（见文末）
> 4. **Step 6**：**必须**通过 MCP 反馈确认表覆盖是否完整
>
> ❌ 禁止：只画几张核心表 | 30+ 表塞进一张图 | 跳过 MCP 确认 | **跳过数据库直连直接用 DDL**

## 分析要点

1. **实体清单：** **全部**业务表（表名、注释、字段数、主键），不能只列几张核心表
2. **实体关系：** 一对一、一对多、多对多
3. **ER 图：** 使用 Mermaid erDiagram 展示，**必须覆盖全部表**

## ER 图完整性要求（重要）

- ER 图必须覆盖所有业务表，不能只画几张核心表
- 当表数量较多（≥15 张）时，**必须按业务域分组**，每组一张独立的 ER 图，每张 ER 图配标题说明所属域
- 分组建议：按表名前缀、功能模块、生命周期阶段（如正式表/历史表/审计表）等维度分组
- 每张 ER 图中的实体应包含主键和 3-5 个核心业务字段（不必列出全部字段），以保持可读性
- 实体间关系线必须标注关联字段名

## 分析方法（优先级从高到低，严格按序尝试）

### 方式一：数据库直连提取（推荐，最准确）

**第一步：定位数据库连接信息。** 按以下示例位置依次查找：

| 技术栈 | 常见配置文件位置 | 关键字段 |
|--------|-----------------|----------|
| Java/Spring Boot | `src/main/resources/application.yml`<br>`src/main/resources/application.properties`<br>`src/main/resources/application-{profile}.yml`<br>`src/main/resources/bootstrap.yml` | `spring.datasource.url`<br>`spring.datasource.username`<br>`spring.datasource.password` |
| Java/Spring (多模块) | `{server模块}/src/main/resources/application.yml`<br>或项目根目录 `config/application.yml` | 同上 |
| Node.js | `.env`、`.env.local`、`.env.production`<br>`config/database.js`、`knexfile.js`<br>`prisma/schema.prisma` | `DATABASE_URL`、`DB_HOST`、`DB_PORT` |
| Python/Django | `settings.py`、`settings/{env}.py` | `DATABASES['default']` |
| Python/FastAPI/Flask | `.env`、`config.py`、`alembic.ini` | `SQLALCHEMY_DATABASE_URI` |
| Go | `config.yaml`、`config.toml`、`.env` | `dsn`、`host`、`port`、`dbname` |
| .NET | `appsettings.json`、`appsettings.{env}.json` | `ConnectionStrings` |

> **注意：** 配置文件中可能使用环境变量占位符（如 `${DB_HOST:localhost}`），需要提取实际默认值或尝试 Nacos/Apollo 等配置中心的本地缓存。

**第二步：** 使用提取到的连接信息直连数据库，获取全量表结构。

**方法 A（优先）：** 运行本 SKILL 自带脚本 `scripts/db-schema-extractor.py`（相对于 SKILL 根目录，即 `SKILL.md` 所在目录）：

```bash
# SKILL_DIR = SKILL.md 所在目录（Agent 读取 SKILL.md 时已知该路径）
python {SKILL_DIR}/scripts/db-schema-extractor.py --jdbc "jdbc:mysql://host:3306/dbname" --user xxx --password xxx

# 输出 Markdown 格式
python {SKILL_DIR}/scripts/db-schema-extractor.py --jdbc "..." --user xxx --password xxx --format markdown

# 排除框架表
python {SKILL_DIR}/scripts/db-schema-extractor.py --jdbc "..." --user xxx --password xxx --exclude "flyway_.*|qrtz_.*"
```

> Agent 实际执行时需将 `{SKILL_DIR}` 替换为读取本 reference 文件时的父级目录路径（即去掉 `/references/chapter-8-data-model.md` 后的部分）。

**方法 B（脚本依赖缺失时的兜底）：** 直接用 Python 一行代码连接：

```bash
# MySQL
python -c "import pymysql; conn=pymysql.connect(host='HOST',port=PORT,user='USER',password='PASS',database='DB'); cur=conn.cursor(); cur.execute('SHOW TABLES'); [print(r[0]) for r in cur.fetchall()]; conn.close()"

# PostgreSQL
python -c "import psycopg2; conn=psycopg2.connect(host='HOST',port=PORT,user='USER',password='PASS',dbname='DB'); cur=conn.cursor(); cur.execute(\"SELECT tablename FROM pg_tables WHERE schemaname='public'\"); [print(r[0]) for r in cur.fetchall()]; conn.close()"
```

获取表清单后，再逐表执行 `SHOW CREATE TABLE` 获取完整字段定义。

**Agent 拿到数据后的工作步骤：**

1. 将全部表按业务域分组（根据表名前缀、命名约定、注释等信息分组）
2. 为每个业务域绘制独立的 Mermaid erDiagram，每个实体只列主键和核心字段
3. 分析表之间的逻辑关系（通过外键、命名约定如 `xxx_id`、业务语义等），在图中标注关联关系
4. 输出完整的实体清单表格（序号、业务域、表名、说明、字段数、关联实体）

如果数据库不可达（网络隔离、VPN 等），回退到方式二。

### 方式二：DDL 文件直接解析（数据库不可达时的首选回退）

**适用条件：** 数据库不可达，但项目中存在完整的 DDL/建表脚本文件。

**优势：** 一个文件包含全部表定义 + 索引 + 注释，无需网络连接，无需逐个读取 Entity 文件，效率远高于方式二。

**查找方式：**
```bash
Glob: **/sql/**/*.sql, **/db/**/*.sql, **/schema*.sql, **/init*.sql, **/ddl*.sql
```

**使用方式：** 直接 Read 该文件，即可获取全量表结构。然后按上方"Agent 拿到数据后的工作步骤"执行分组 + ER 图绘制。

**回退条件：** DDL 文件不存在、仅包含增量 ALTER 而非完整建表语句、或文件过旧与代码不符时，继续使用方式三。

### 方式三：从代码推断（ORM 实体/Model）

按语言查找 ORM 实体文件：

| 语言/框架 | ORM/数据访问 | 实体文件 Glob | 关键注解/标记 |
|-----------|-------------|-------------|-------------|
| **Java/JPA** | Hibernate, Spring Data JPA | `**/*Entity.java`, `**/entity/**/*.java`, `**/domain/**/*.java` | `@Entity`, `@Table`, `@Column`, `@OneToMany`, `@ManyToOne` |
| **Java/MyBatis-Plus** | MyBatis-Plus | `**/*Entity.java`, `**/entity/**/*.java` | `@TableName`, `@TableField`, `@TableId` |
| **Go/GORM** | GORM | `**/model/*.go`, `**/models/*.go`, `**/entity/*.go` | `gorm:"column:xxx"`, `gorm:"foreignKey:xxx"` |
| **Go/Ent** | Ent | `**/ent/schema/*.go` | `field.`, `edge.` |
| **Python/Django** | Django ORM | `**/models.py`, `**/models/*.py` | `models.Model`, `models.ForeignKey`, `models.CharField` |
| **Python/SQLAlchemy** | SQLAlchemy | `**/models/*.py`, `**/model.py` | `Column(`, `relationship(`, `ForeignKey(`, `__tablename__` |
| **Python/Tortoise** | Tortoise ORM | `**/models/*.py` | `fields.`, `ForeignKeyField`, `class Meta: table =` |
| **Node/Prisma** | Prisma | `prisma/schema.prisma` | `model`, `@relation`, `@id`, `@map` |
| **Node/TypeORM** | TypeORM | `**/*.entity.ts` | `@Entity()`, `@Column()`, `@ManyToOne()`, `@OneToMany()` |
| **Node/Sequelize** | Sequelize | `**/models/*.{js,ts}` | `DataTypes.`, `Model.init`, `belongsTo`, `hasMany` |
| **Node/Mongoose** | Mongoose (MongoDB) | `**/models/*.{js,ts}`, `**/*.schema.ts` | `new Schema({`, `mongoose.model(`, `ref:` |
| **.NET/EF Core** | Entity Framework Core | `**/Models/*.cs`, `**/Entities/*.cs` | `[Table]`, `DbSet<`, `HasOne`, `HasMany`, `IEntityTypeConfiguration` |
| **Rust/Diesel** | Diesel | `**/schema.rs`, `**/models.rs` | `table!`, `#[derive(Queryable)]`, `joinable!` |
| **Rust/SeaORM** | SeaORM | `**/entity/*.rs` | `#[derive(DeriveEntityModel)]`, `impl Related<` |
| **PHP/Eloquent** | Laravel Eloquent | `**/Models/*.php` | `$table`, `$fillable`, `belongsTo()`, `hasMany()` |
| **Ruby/ActiveRecord** | Rails ActiveRecord | `**/models/*.rb` | `belongs_to`, `has_many`, `has_one` |

### 方式四：从数据库迁移文件推断

| 语言/框架 | 迁移工具 | 迁移文件位置 |
|-----------|---------|-------------|
| **Java** | Flyway | `**/db/migration/*.sql`, `**/flyway/*.sql` |
| **Java** | Liquibase | `**/changelog/*.xml`, `**/changelog/*.yaml` |
| **Go** | golang-migrate | `**/migrations/*.sql` |
| **Go** | goose | `**/migrations/*.sql` |
| **Python** | Alembic | `**/alembic/versions/*.py` |
| **Python** | Django | `**/migrations/*.py` |
| **Node** | Prisma | `prisma/migrations/**/*.sql` |
| **Node** | Knex | `**/migrations/*.{js,ts}` |
| **Node** | TypeORM | `**/migrations/*.ts` |
| **.NET** | EF Migrations | `**/Migrations/*.cs` |
| **PHP** | Laravel | `**/database/migrations/*.php` |
| **Ruby** | Rails | `**/db/migrate/*.rb` |
| **Rust** | Diesel | `**/migrations/*/up.sql` |

### NoSQL 数据模型处理

对于使用 NoSQL 数据库的项目，调整 ER 图的展示方式：

| 数据库类型 | 模型分析方式 | ER 图调整 |
|-----------|-------------|----------|
| **MongoDB** | 从 Schema 定义或 Model 文件分析嵌套文档结构 | 使用 erDiagram 展示 Collection 间的引用关系（`ref` 字段） |
| **Redis** | 从代码中搜索 key 命名模式和数据结构使用 | 不画 ER 图，改为列出主要 key 模式表（key pattern / 数据类型 / 用途 / TTL） |
| **DynamoDB** | 从 table 定义和 GSI 分析 | 展示 Table + GSI 的 PK/SK 设计 |
| **Elasticsearch** | 从 mapping 定义分析 | 列出 Index 和主要字段，不强制画 ER 图 |

## 调研失败回退策略

| 情况 | 回退方案 |
|------|---------|
| 数据库不可达（网络隔离/VPN） | 方式二（DDL）→ 方式三（ORM 实体）→ 方式四（迁移文件）依次尝试 |
| ORM 实体文件不存在（纯 SQL 项目） | 直接从 DDL 文件（方式二）或迁移文件（方式四）提取表结构 |
| 无 DDL/Migration 也无 Entity | 从代码中搜索 SQL 语句（`CREATE TABLE`、`INSERT INTO`）推断表结构 |
| NoSQL 项目无明确 Schema 定义 | 从代码中搜索集合/索引操作（`createCollection`、`createIndex`）推断模型 |
| 表数过多（100+） | 只覆盖核心业务表，框架表/审计表/临时表可列清单不画 ER 图 |

## 常见不足

- ❌ 只画了几张核心表的 ER 图，大量表未覆盖
- ❌ 30+ 张表全塞进一张 ER 图，导致无法阅读
- ❌ 实体中列出全部字段，图表过于冗长
- ❌ 未处理 NoSQL 数据模型（MongoDB/Redis/ES），直接跳过

## 调研动作清单（严格按顺序执行，禁止跳步）

1. `Read` 配置文件（application.yml/.env 等）提取数据库连接信息（host/port/user/password/database）
2. `Shell` 尝试数据库直连：优先使用本 SKILL 的 `scripts/db-schema-extractor.py`（见上方方法 A）；若依赖缺失，用方法 B 的一行 Python 连接
3. **只有当步骤 2 连接失败时**（网络不通/依赖缺失/认证失败），按序回退：方式二 `Read` DDL → 方式三 `Glob` Entity → 方式四 `Read` Migration
4. **无论使用哪种数据源**，都必须用 `Grep` 搜索 ORM 模型注解（参考方式三的"关键注解"列）交叉验证是否有遗漏表
5. 基于提取的数据，按业务域分组绘制 ER 图

**何时跳过：** 无数据库或数据模型简单的项目

---

## 章节 8 专项自检（写入后强制执行）

> 数据源优先级已在上方"调研动作清单"中明确，此处不再重复。

**自检项：**
1. **表覆盖检查：** 确认 ER 图覆盖了数据库中所有业务表（排除 flyway/migration 等框架表）。如果数据库可达，以数据库实际表数为准（不是 Entity 文件数！）
2. **交叉验证：** 用 `Grep` 搜索项目中的表名/模型定义注解（参考方式三中各语言的"关键注解/标记"列），验证是否有 Entity/Model 存在但 ER 图遗漏的表
3. **关系正确性：** 对照 Entity 代码中的外键字段，确认 ER 图中的关联线是否正确
4. **分组合理性：** 确认表按业务域分组后，每个分组的表数量在 3-8 张之间（过多则细分，过少则合并）

**自检通过后：** 通过 MCP 反馈向用户确认表覆盖是否完整。
