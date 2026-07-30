# Hermes Memory + MySQL 持久化设计文档（Plan 2）

- 日期：2026-07-15
- 项目代号：hermes-java-agent
- 关联文档：`2026-04-20-hermes-java-agent-design.md`（总体设计，§4.4 记忆系统、§6 数据库设计）
- 关联计划：`2026-04-23-hermes-java-foundation.md`（Plan 1，已完成）
- 本文档对应总体设计文档 §12 阶段 4：**持久化记忆（MySQL 表结构与检索）**

## 1. 目标与范围

### 1.1 目标

在已完成的 Plan 1 基础骨架之上，新建 `hermes-memory` 模块，把数据库中已建好的 6 张表接入代码，使：

1. 会话与消息从内存实现切换为 MySQL 持久化，进程重启后历史不丢
2. 提供长期记忆（`memory_record`）的写入与两级检索
3. 提供用户画像（`user_profile`）的读写
4. 短期记忆窗口在 Agent 主循环中生效
5. 为 Plan 3（Learning）预置 `experience_record` / `skill_record` 的数据访问层

### 1.2 非目标（留给后续计划）

- 学习循环、技能提取与审核逻辑（Plan 3）
- 子智能体、消息网关（Plan 4）
- 流式 API 及其余 REST 接口（`/api/session`、`/api/memories` 等）
- 可观测性、审计日志、安全审批
- 向量检索（按总体设计留作后续扩展）
- **自动化集成测试（Testcontainers / 真连 MySQL）**——本计划不写

## 2. 数据库现状核对

数据库 `hermes` 中 6 张表已按总体设计 §6 建好，字符集 utf8mb4，核对结论：

- `conversation_session`：`id bigint AUTO_INCREMENT` 主键；含 `user_id`、`channel_type`、`title`、`status`（默认 `ACTIVE`）、`model_name`、`created_at`、`updated_at`
- `conversation_message`：`id bigint` 主键，`session_id bigint` 外键（有索引），`role`、`content text`、`tool_call_json json`、`token_usage json`、`created_at`
- `memory_record`：`id`、`user_id`（索引）、`session_id`（可空）、`memory_type`（索引）、`title`、`content text`、`tags_json json`、`score double`、`source`（默认 `USER_INPUT`）、`created_at`、`updated_at`
- `user_profile`：`id`、`user_id`（UNIQUE）、`profile_json json`、`summary text`、`updated_at`
- `experience_record`：`id`、`session_id`（索引）、`trace_json json`、`outcome`、`score double`、`created_at`
- `skill_record`：`id`、`skill_name`、`description`、`skill_content text`、`status`（默认 `DRAFT`，索引）、`confidence double`、`source_experience_id`、`created_at`、`updated_at`

### 2.1 需要的唯一 DDL 变更

`conversation_session` 缺少一个用于承载 API 传入字符串会话 ID 的外部键。新增：

```sql
ALTER TABLE conversation_session
  ADD COLUMN session_key VARCHAR(64) NOT NULL AFTER id,
  ADD UNIQUE KEY uk_session_key (session_key);
```

除此之外不改动任何已有表结构。

## 3. 关键设计决策

以下 5 项为本次确认的决策，覆盖总体设计留下的开放点。

### 3.1 会话标识：新增 `session_key` 外部键

问题：DB 中 `conversation_session.id` 是 `bigint` 自增，而 Plan 1 代码的 `AgentRequest.sessionId` 是 String（如 `"session-1"`、`"rest-1"`）。

决策：**给 `conversation_session` 增加 `session_key varchar(64) UNIQUE` 列**，存放 API 传入的字符串 ID；内部 `bigint id` 仍作主键与所有外键。

后果：

- `hermes-common` 契约**零改动**，REST/CLI 入口**零改动**
- MySQL 版 SessionManager 负责 `session_key → 内部 bigint id` 解析；`session_key` 不存在时惰性创建会话行
- 所有子表（message / memory / experience）通过内部 `bigint id` 关联

### 3.2 计划范围：6 表全建实体，只实现 3 块业务

决策：6 张表**全部**创建 JPA 实体 + Repository（含 `experience_record` / `skill_record`），但本计划**只实现**会话/消息、长期记忆、用户画像的读写与检索。experience/skill 只到"实体 + Repository"层，不含任何学习逻辑——为 Plan 3 铺路。

### 3.3 检索实现：MySQL LIKE + 元数据过滤

`MemoryRetriever` 采用总体设计 §4.4.4 的两级检索：

1. 元数据过滤：`user_id` / `session_id`（可选）/ `memory_type`（可选）/ 时间范围
2. 文本相关性：`content LIKE %keyword%`，按 `score` 倒序取 TopN

零额外依赖。向量检索、全文索引按总体设计留作后续扩展。

### 3.4 记忆接入：在 AgentLoop 内部读写

决策：记忆读写在 `DefaultAgentLoop` 内部生效（非 Runtime 层）。

- `DefaultAgentLoop` 构造新增依赖：`SessionManager`、`MemoryRetriever`、短期窗口大小 `shortTermWindow`
- 循环开始：按 `sessionId` 载入持久化历史 → 截取最近 `shortTermWindow`（默认 20）轮 → 检索相关长期记忆 → 一并注入 prompt
- 循环结束：出站 assistant 消息落库
- `DefaultAgentRuntime` 变薄，不再自行 append
- 短期窗口大小从 `hermes.memory.short-term-window`（默认 20）注入

权衡记录：此选择把持久化耦合进核心循环，`DefaultAgentLoop` 与 Plan 1 的 `DefaultAgentLoopTest` 需相应改造（用内存桩保持单元测试可运行）。

### 3.5 测试策略：仅单元测试，无集成测试

决策：**不写 Testcontainers / 真连 MySQL 的自动化集成测试。**

- 纯逻辑用单元测试（内存/mock）覆盖：`MemoryRetriever` 的过滤+排序、JSON 转换、`DefaultAgentLoop` 短期窗口注入行为（内存桩实现）
- Repository / `JpaSessionManager` 等必须真连库才能验证的部分：**手动冒烟验证**——启动 app → 打一轮对话 → 直接查库确认 `conversation_session` / `conversation_message` 落库
- 全量 `mvn test` 保持通过

## 4. 模块与分层

新增模块 `hermes-memory`：

```text
hermes-memory/
├── pom.xml                    # 依赖 hermes-common、spring-boot-starter-data-jpa、mysql-connector-j
└── src/main/java/com/hermes/agent/memory/
    ├── entity/                # JPA 实体 ×6（全部表）
    ├── repository/            # Spring Data JPA Repository ×6
    ├── service/               # ShortTermMemoryService / LongTermMemoryService / UserProfileService
    ├── retriever/             # MemoryRetriever（两级检索）
    ├── session/               # JpaSessionManager（实现 hermes-core 的 SessionManager 接口）
    └── support/               # Jackson JSON 转换器（tags_json / tool_call_json / profile_json）
```

依赖关系：

- `SessionManager` 接口仍保留在 `hermes-core`；MySQL 实现 `JpaSessionManager` 放在 `hermes-memory`
- `hermes-core` 依赖 `hermes-memory`（`DefaultAgentLoop` 需要 `MemoryRetriever`）
- `hermes-app` 增加 `spring-boot-starter-data-jpa` + `mysql-connector-j`，装配 MySQL 实现替换 `InMemorySessionManager`
- `hermes-app` 的 `application.yml` 增加 datasource、JPA、`hermes.memory.short-term-window` 配置

## 5. 数据流（会话持久化后）

```text
用户/渠道输入
→ AgentRuntime.handle
→ DefaultAgentLoop.run
   → SessionManager 按 session_key 解析/创建会话，载入持久化历史
   → 截取最近 N 轮（短期记忆窗口）
   → MemoryRetriever 检索相关长期记忆（元数据过滤 + LIKE）
   → PromptBuilder 组装（系统提示 + 长期记忆摘要 + 短期历史 + 本轮输入）
   → LlmGateway 调用
   → 工具调用循环（同 Plan 1）
   → 出站 assistant 消息落库
→ 返回 AgentResponse
```

## 6. 错误处理

- 数据库不可用：`JpaSessionManager` 抛 `MemoryAccessException`（新增，继承 `AgentException`），由上层决定降级
- `session_key` 并发创建：依赖 `uk_session_key` 唯一约束兜底，捕获约束冲突后重查
- JSON 反序列化失败：记录并回退为空集合/空对象，不阻断主流程

## 7. 验证策略

1. `mvn -q -f hermes-java/pom.xml test` 全量通过（仅单元测试）
2. 手动冒烟：
   - 启动 `hermes-app`（连本地 MySQL）
   - `curl POST /api/chat` 打两轮对话（同一 sessionId）
   - 查 `conversation_session`（应有 1 行，`session_key` 匹配）与 `conversation_message`（应有 4 行：2 user + 2 assistant）
   - 重启 app，第三轮对话确认历史仍在

## 8. 决策摘要

| 决策点 | 结论 |
|---|---|
| 会话标识 | 新增 `session_key varchar(64) UNIQUE`，契约零改动 |
| 计划范围 | 6 表全建实体+Repository，只实现会话/长期记忆/画像业务 |
| 检索实现 | MySQL LIKE + 元数据过滤两级检索 |
| 记忆接入 | 在 `DefaultAgentLoop` 内部读写，短期窗口 20 |
| 测试策略 | 仅单元测试，无集成测试，DB 部分手动冒烟 |

## 9. 后续计划

- **Plan 3 — Learning + Skills**：基于本计划预置的 experience/skill 数据访问层，实现经验采集、技能草稿、审核流程
- **Plan 4 — 子智能体 + 网关 + 加固**
