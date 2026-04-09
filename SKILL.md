# SKILL.md — ADR Generator（架构决策记录）

## 触发场景

用户提到以下任一关键词时触发：
- `adr`, `架构决策`, `architecture decision`
- `技术选型`, `tech stack`
- `架构评审`, `design doc`
- `RFC`, `request for comments`
- `提案`, `proposal`
- `为什么要选 X 而不是 Y`

## 功能说明

生成标准格式的 Architecture Decision Records，记录技术决策的背景、方案、结论。

**输入**：技术问题或决策场景
**输出**：完整的 ADR 文档

## 核心能力

### 1. ADR 格式（基于 Michael Nygard）

```markdown
# ADR-001: 使用 PostgreSQL 作为主数据库

## 状态
**Accepted**（提议 / 已接受 / 已废弃 / 被替代）

## 背景
我们需要为平台选择主数据库。要求：
- 支持复杂查询（JOIN、子查询）
- 事务支持（ACID）
- 100万+ 用户量级
- 团队有 PostgreSQL 经验

## 决策
**采用 PostgreSQL 15**

## 方案对比

### 选项 1: PostgreSQL 15
优点：
- 成熟的 ACID 支持
- JSONB 类型支持半结构化数据
- 强大的索引（GIN/BRIN/GiST）
- 团队有经验
- 丰富的生态（PostGIS、pgvector）
- 托管服务多（RDS、Supabase、Neon）

缺点：
- 水平扩展需要额外方案（ Citus/pg_partman）
- 写入密集型场景不如 MongoDB

### 选项 2: MongoDB
优点：
- 文档模型，灵活 schema
- 内置水平扩展（分片）

缺点：
- 事务支持有限
- 团队不熟悉
- JOIN 能力弱

### 选项 3: MySQL 8
优点：团队有经验、生态丰富
缺点：JSON 支持不如 PG、索引能力弱

## 结论
选择 PostgreSQL 15，理由：
1. ACID + 复杂查询 > NoSQL 的灵活性
2. 100万用户 PG 完全能扛
3. 未来可扩展方向多（Citus 水平扩展、pgvector AI 向量搜索）

## 后果

### 正面
- 开发效率高（强类型、强约束）
- 数据一致性有保障
- 支持地理信息（PostGIS）
- 向量搜索支持（pgvector）

### 负面
- 需要处理水平扩展（未来课题）
- 运维复杂度比 MySQL 高

## 相关决策
- ADR-002: 使用 Redis 作为缓存
- ADR-003: 部署到 Kubernetes
```

### 2. 简化版（小型决策）

```markdown
# ADR-042: 使用 pydantic 进行数据验证

## 状态
Accepted

## 决策
在所有 API 层使用 pydantic 进行请求/响应数据验证，替代手动类型检查。

## 理由
- 类型安全 + 运行时验证
- 自动生成 OpenAPI schema
- 团队已熟悉

## 后果
- 需迁移现有验证代码
- 性能略有开销（可忽略）
```

### 3. ADR 索引文件

```markdown
# Architecture Decision Records

| ID | 日期 | 标题 | 状态 |
|----|------|------|------|
| ADR-001 | 2024-01 | PostgreSQL 作为主数据库 | Accepted |
| ADR-002 | 2024-02 | Redis 作为缓存层 | Accepted |
| ADR-003 | 2024-03 | 部署到 Kubernetes | Accepted |
| ADR-004 | 2024-05 | 废弃 jQuery | Deprecated |
```

## ADR 生命周期

| 状态 | 含义 |
|------|------|
| Proposed | 正在评审中 |
| Accepted | 已接受，待实施 |
| Deprecated | 已废弃，原因记录 |
| Superseded | 被新 ADR 替代 |
| Rejected | 明确否决，说明原因 |

## 存放位置

```
docs/
  adr/
    INDEX.md
    ADR-001-postgresql-main-db.md
    ADR-002-redis-caching.md
```
