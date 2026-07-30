# Hermes Java Agent Framework 设计文档

- 日期：2026-04-20
- 项目代号：hermes-java-agent
- 目标：使用 Java 17 + Spring Boot + Spring AI + MySQL 构建一个思路与 Hermes Agent 一致的智能体框架，具备多模型支持、工具调用、分层记忆、学习循环、子智能体、CLI/REST/消息网关多通道接入能力。

## 1. 目标与范围

### 1.1 项目目标
构建一个面向生产可扩展的 Java 智能体框架，核心能力与 Hermes Agent 保持一致：

1. 多 LLM Provider 原生支持
2. 智能体主循环（推理 → 工具调用 → 结果整合 → 响应）
3. 分层记忆系统（短期记忆、长期记忆、用户画像）
4. 学习循环（从对话与任务中提取技能并持续优化）
5. 子智能体机制（并行处理独立任务）
6. 多交互入口（CLI、REST API、消息网关）
7. 可扩展工具体系
8. 可观测、可测试、可部署

### 1.2 非目标
首版不包含以下内容：

1. 图形化 Web 管理后台
2. 分布式微服务拆分部署
3. 多租户权限中心
4. 强依赖某一家向量数据库厂商
5. 自动修改自身源码并热重载

这些能力可在后续版本演进，但不作为首版必需范围。

## 2. 总体架构

采用 **Maven 多模块 + Spring Boot 模块化单体架构**。

原因：

1. 与 Hermes Agent 的核心思想一致：统一 Agent Runtime，模块解耦而非分布式碎片化
2. Java/Spring 的依赖注入与自动装配天然适合模块化边界
3. 部署简单，单进程即可启动完整系统
4. 后续如需水平扩展，可按模块逐步拆分为独立服务

### 2.1 模块划分

```text
hermes-java/
├── pom.xml
├── hermes-common        # 公共模型、异常、常量、SPI 接口
├── hermes-llm           # Spring AI 封装，多 Provider 适配
├── hermes-core          # Agent 主循环、任务编排、子智能体
├── hermes-memory        # 短期/长期记忆、用户画像、检索
├── hermes-learning      # 技能提取、经验归档、学习循环
├── hermes-tools         # 工具定义、注册、执行、内置工具
├── hermes-cli           # 命令行 REPL
├── hermes-server        # REST API
├── hermes-gateway       # Telegram/微信/Discord/Slack 等渠道适配
└── hermes-app           # 启动器、配置聚合、自动装配
```

### 2.2 运行时分层

```text
Channel Layer (CLI / REST / Gateway)
        ↓
Agent Application Layer
        ↓
Agent Runtime (Loop / Planner / Tool Orchestrator / Sub-Agent)
        ↓
Capability Layer (LLM / Memory / Learning / Tools)
        ↓
Persistence Layer (MySQL / Files / Vector Store)
```

## 3. 技术选型

| 领域 | 选型 |
|---|---|
| 语言 | Java 17 |
| 构建 | Maven 多模块 |
| 核心框架 | Spring Boot 3.x |
| AI 能力 | Spring AI |
| Web | Spring Web / Spring WebFlux（二选一，首版默认 Spring Web） |
| 数据访问 | Spring Data JPA |
| 数据库 | MySQL 8.x |
| 缓存 | Caffeine / Redis（首版默认本地 Caffeine，可选 Redis） |
| JSON | Jackson |
| CLI | JLine3 |
| 调度 | Spring Scheduling + Quartz（需要持久化任务时启用 Quartz） |
| 可观测性 | Micrometer + Actuator |
| 测试 | JUnit 5 + Mockito + Testcontainers |
| 日志 | SLF4J + Logback |

### 3.1 AI 框架选择理由
使用 **Spring AI** 作为 LLM 交互基础层，而不是完全自研 HTTP SDK：

1. 已支持 OpenAI、Anthropic、Gemini、Ollama 等多 Provider
2. 与 Spring Boot 自动配置集成良好
3. 支持 Chat、Tool Calling、Embedding、Advisor 等基础能力
4. 可减少重复造轮子，把精力集中在 Hermes 风格的 Agent Runtime、Memory、Learning 上

### 3.2 仍需自研的部分
虽然使用 Spring AI，但以下 Hermes 特有能力需要自研：

1. Agent 主循环与中间状态管理
2. 工具注册与工具执行编排
3. 分层记忆策略
4. 学习循环与技能沉淀
5. 子智能体协作机制
6. 多渠道统一会话模型

## 4. 核心模块设计

## 4.1 hermes-common
职责：定义跨模块共享的基础模型与接口。

关键内容：

- `AgentRequest`
- `AgentResponse`
- `ConversationMessage`
- `ToolCallRequest`
- `ToolCallResult`
- `MemoryRecord`
- `SkillRecord`
- `ChannelType`
- `AgentException` 体系
- SPI 接口与事件模型

约束：

- 不依赖具体基础设施
- 只放通用模型与稳定接口
- 不包含业务实现

## 4.2 hermes-llm
职责：对 Spring AI 做二次封装，向上提供统一的 LLM Gateway。

核心接口：

- `LlmGateway`
- `ModelRouter`
- `PromptBuilder`
- `ToolCallAdapter`
- `StreamingResponseHandler`

主要能力：

1. Provider 抽象：OpenAI、Anthropic、Gemini、Ollama 等
2. 模型路由：按任务类型、成本、上下文长度选择模型
3. 提示词组装：系统提示、用户消息、记忆摘要、工具定义注入
4. 工具调用协议统一：屏蔽不同厂商 tool call 差异
5. 流式输出支持
6. 重试与限流策略

设计原则：

- Provider 差异在 `hermes-llm` 内部收敛
- 上层 `hermes-core` 不关心具体模型厂商
- 支持将不同会话绑定到不同模型配置

## 4.3 hermes-core
职责：实现智能体运行时，是整个系统的中枢。

核心组件：

### 4.3.1 AgentRuntime
统一对外入口，接收标准化请求并返回响应。

### 4.3.2 AgentLoop
主循环：

1. 接收用户输入
2. 读取相关记忆
3. 构建 Prompt
4. 调用 LLM
5. 解析工具调用
6. 执行工具
7. 将工具结果重新注入上下文
8. 直到生成最终答复或达到终止条件

### 4.3.3 SessionManager
管理会话生命周期、上下文窗口、会话元数据。

### 4.3.4 SubAgentManager
创建和管理子智能体，用于并行执行可拆分任务。

### 4.3.5 Orchestrator
负责多步骤任务编排，包括：

- 任务拆解
- 子任务分发
- 结果汇总
- 超时与取消

### 4.3.6 AgentPolicyEngine
定义运行规则：

- 最大工具调用轮数
- 最大 token/成本限制
- 工具白名单/黑名单
- 特定渠道的输出约束

## 4.4 hermes-memory
职责：提供分层记忆能力。

### 4.4.1 记忆层次

#### 短期记忆
- 当前会话上下文
- 最近 N 轮消息
- 当前任务临时变量
- 工具执行轨迹摘要

#### 长期记忆
- 跨会话事实
- 用户偏好
- 任务结果摘要
- 可复用经验条目

#### 用户画像
- 用户基础信息
- 沟通风格偏好
- 常见目标与领域偏好
- 历史交互特征摘要

### 4.4.2 组件设计

- `ShortTermMemoryService`
- `LongTermMemoryService`
- `UserProfileService`
- `MemoryRetriever`
- `MemoryCompressor`
- `MemoryScorer`

### 4.4.3 存储策略

MySQL 存储结构建议：

- `conversation_session`
- `conversation_message`
- `memory_record`
- `user_profile`
- `memory_tag`
- `experience_record`
- `skill_record`

### 4.4.4 检索策略

首版采用两级检索：

1. 元数据过滤（会话、用户、标签、时间范围）
2. 文本相关性检索

向量检索作为可选扩展：

- 可接入 pgvector / Milvus / Elasticsearch / Redis Vector
- 不与首版强耦合

## 4.5 hermes-learning
职责：实现学习循环，使智能体能够从经验中形成可复用技能。

### 4.5.1 核心流程

1. 对完成的任务进行回放与总结
2. 识别成功/失败模式
3. 提取可复用策略或步骤
4. 生成结构化技能草稿
5. 审核并写入技能库
6. 在后续任务中检索并注入相关技能

### 4.5.2 核心组件

- `ExperienceCollector`
- `InteractionAnalyzer`
- `SkillExtractor`
- `SkillReviewer`
- `SkillRepository`
- `SkillInjector`

### 4.5.3 学习策略

为避免“错误经验污染系统”，首版采用 **半自动学习**：

1. 自动提取技能草稿
2. 标记来源与置信度
3. 由策略引擎或人工审批后启用

这比完全自动写入更稳妥，能减少错误模式被放大。

## 4.6 hermes-tools
职责：提供可扩展工具框架。

### 4.6.1 工具模型

每个工具包含：

- 名称
- 描述
- 参数 Schema
- 权限级别
- 超时配置
- 可否并行执行
- 执行器实现

### 4.6.2 核心组件

- `ToolRegistry`
- `ToolDefinitionFactory`
- `ToolExecutor`
- `ToolPermissionChecker`
- `ToolAuditLogger`

### 4.6.3 内置工具类型

- 文件工具
- Shell/命令执行工具
- HTTP/Web 工具
- 搜索工具
- 时间与调度工具
- 数据库查询工具
- 自定义业务工具

### 4.6.4 安全边界

工具系统必须内置安全控制：

1. 工具权限分级
2. 高风险工具显式确认策略
3. 参数校验
4. 执行日志留痕
5. 超时、中断、资源限制

## 4.7 hermes-cli
职责：提供本地命令行交互入口。

能力：

- REPL 对话
- 多行输入
- 流式输出
- 历史记录
- slash command
- 当前会话切换
- 模型切换
- 调试模式

关键接口：

- `CliApplication`
- `CommandDispatcher`
- `CliSessionBinder`

## 4.8 hermes-server
职责：提供统一 REST API。

首版接口：

- `POST /api/chat`
- `POST /api/chat/stream`
- `POST /api/session`
- `GET /api/session/{id}`
- `POST /api/tools/execute`
- `GET /api/models`
- `GET /api/memories`
- `POST /api/skills/review`

约束：

- REST 层只做协议转换，不承载核心业务逻辑
- 所有能力复用 `hermes-core`

## 4.9 hermes-gateway
职责：适配外部消息渠道。

统一模型：

- `IncomingMessage`
- `OutgoingMessage`
- `ChannelSessionBinding`

渠道实现：

- Telegram
- Discord
- Slack
- 微信

渠道约束需要被标准化处理：

- 消息长度限制
- Markdown/富文本差异
- 文件上传方式差异
- Webhook 与轮询模式差异

## 4.10 hermes-app
职责：系统装配入口。

能力：

- Spring Boot 启动
- 模块自动装配
- 配置加载
- Bean 装配与覆盖
- 健康检查
- Actuator 暴露

## 5. 关键数据流

## 5.1 标准对话流

```text
用户/渠道输入
→ Channel Adapter
→ AgentRuntime
→ SessionManager 取上下文
→ MemoryRetriever 取相关长期记忆/技能
→ LlmGateway 调用模型
→ 若返回工具调用
   → ToolExecutor 执行工具
   → 工具结果写入短期记忆
   → 再次进入 AgentLoop
→ 输出最终答复
→ 写入会话记录
→ 异步写入经验与长期记忆
```

## 5.2 学习循环数据流

```text
会话结束/任务完成
→ ExperienceCollector 收集轨迹
→ InteractionAnalyzer 分析成功模式
→ SkillExtractor 生成技能草稿
→ SkillReviewer 打分与审核
→ SkillRepository 持久化
→ 后续任务由 SkillInjector 注入相关技能
```

## 5.3 子智能体数据流

```text
主智能体识别可拆分任务
→ Orchestrator 切分子任务
→ SubAgentManager 创建子智能体上下文
→ 子智能体独立推理/工具调用
→ 结果汇总回主智能体
→ 主智能体生成最终答复
```

## 6. 数据库设计

首版使用 MySQL，字符集 `utf8mb4`。

### 6.1 主要表

#### conversation_session（会话表）
用于保存一次完整会话的基础信息。

| 字段 | 中文说明 |
|---|---|
| id | 会话主键 ID |
| user_id | 用户 ID，用于区分不同用户 |
| channel_type | 渠道类型，如 CLI、REST、Telegram、微信 |
| title | 会话标题，可由首轮问题或摘要生成 |
| status | 会话状态，如进行中、已结束、已归档 |
| model_name | 当前会话绑定的模型名称 |
| created_at | 会话创建时间 |
| updated_at | 会话最后更新时间 |

#### conversation_message（消息表）
用于保存会话中的逐条消息记录。

| 字段 | 中文说明 |
|---|---|
| id | 消息主键 ID |
| session_id | 所属会话 ID，关联 conversation_session |
| role | 消息角色，如 system、user、assistant、tool |
| content | 消息正文内容 |
| tool_call_json | 工具调用原始数据，JSON 格式 |
| token_usage | 当前消息对应的 token 消耗信息 |
| created_at | 消息创建时间 |

#### memory_record（记忆表）
用于保存长期记忆、事实、偏好、任务摘要等可检索内容。

| 字段 | 中文说明 |
|---|---|
| id | 记忆主键 ID |
| user_id | 所属用户 ID |
| session_id | 来源会话 ID，可为空，表示跨会话沉淀 |
| memory_type | 记忆类型，如事实、偏好、摘要、经验 |
| title | 记忆标题 |
| content | 记忆正文内容 |
| tags_json | 记忆标签集合，JSON 格式 |
| score | 记忆重要度或相关性分值 |
| source | 记忆来源，如用户输入、系统总结、学习循环 |
| created_at | 记忆创建时间 |
| updated_at | 记忆更新时间 |

#### user_profile（用户画像表）
用于保存用户长期稳定特征与偏好信息。

| 字段 | 中文说明 |
|---|---|
| id | 用户画像主键 ID |
| user_id | 用户 ID |
| profile_json | 用户画像结构化内容，JSON 格式 |
| summary | 用户画像摘要文本 |
| updated_at | 用户画像最后更新时间 |

#### experience_record（经验表）
用于保存任务执行轨迹与学习循环输入材料。

| 字段 | 中文说明 |
|---|---|
| id | 经验主键 ID |
| session_id | 来源会话 ID |
| trace_json | 执行轨迹详情，JSON 格式 |
| outcome | 任务结果，如成功、失败、部分成功 |
| score | 本次经验质量评分 |
| created_at | 经验创建时间 |

#### skill_record（技能表）
用于保存从经验中提取出的技能内容及其状态。

| 字段 | 中文说明 |
|---|---|
| id | 技能主键 ID |
| skill_name | 技能名称 |
| description | 技能说明 |
| skill_content | 技能具体内容，可为步骤、策略或模板 |
| status | 技能状态，如草稿、待审核、已启用、已废弃 |
| confidence | 技能置信度 |
| source_experience_id | 来源经验 ID，关联 experience_record |
| created_at | 技能创建时间 |
| updated_at | 技能更新时间 |

### 6.2 设计原则

1. 聊天原始记录与抽象记忆分开存储
2. 经验与技能分开，避免直接污染技能库
3. JSON 字段用于保留可扩展结构，但核心检索字段保持结构化

## 7. 配置设计

采用 Spring Boot YAML 配置，分层如下：

```yaml
hermes:
  agent:
    max-tool-rounds: 8
    enable-sub-agents: true
  llm:
    default-provider: openai
    default-model: gpt-4.1
  memory:
    short-term-window: 20
    enable-learning: true
  tools:
    shell:
      enabled: false
  gateway:
    telegram:
      enabled: false
```

配置要求：

1. 模块有默认值，可局部覆盖
2. 高风险工具默认关闭
3. 不同环境支持 profile 化配置

## 8. 错误处理与韧性设计

### 8.1 错误分类

- `UserInputException`
- `ModelInvocationException`
- `ToolExecutionException`
- `MemoryAccessException`
- `ChannelAdapterException`
- `PolicyViolationException`

### 8.2 处理策略

1. Provider 调用失败：可重试的错误进行指数退避重试
2. 工具执行失败：记录错误并回传给 AgentLoop，由模型决定是否降级处理
3. 非法策略命中：立即拒绝执行
4. 长耗时任务：支持取消、超时、熔断
5. 渠道发送失败：记录并重试有限次数

### 8.3 审计与追踪

需要记录：

- 会话级 trace id
- 模型调用耗时与 token 消耗
- 工具调用输入摘要与输出摘要
- 高风险操作确认记录
- 子智能体执行链路

## 9. 安全设计

### 9.1 基本原则

1. 默认最小权限
2. 工具参数严格校验
3. Prompt 注入与工具越权隔离
4. 高风险动作可配置审批
5. 敏感数据脱敏日志

### 9.2 重点防护

- 防止 prompt 注入导致未授权工具执行
- 防止任意命令执行与目录逃逸
- 防止 API Key 泄露进日志
- 防止跨会话读写他人记忆
- 防止自动学习吸收恶意内容

## 10. 测试策略

### 10.1 单元测试
覆盖：

- AgentLoop 状态迁移
- ToolExecutor 参数校验
- MemoryRetriever 排序逻辑
- SkillExtractor 提取逻辑

### 10.2 集成测试
借助 Testcontainers：

- MySQL 集成测试
- REST API 集成测试
- Spring AI Gateway 集成测试（使用 mock provider 或沙箱模型）

### 10.3 端到端测试
覆盖：

1. CLI 发起对话 → 工具调用 → 响应输出
2. REST 请求 → 流式响应
3. 网关消息 → 会话绑定 → 回复消息
4. 任务完成后学习循环产出技能草稿

### 10.4 非功能测试
- 并发会话压测
- 工具超时恢复测试
- 大上下文对话稳定性测试
- 学习循环误提取回归测试

## 11. 可观测性设计

通过 Actuator + Micrometer 暴露指标：

- 模型调用次数
- 平均响应时间
- 工具执行成功率
- 会话活跃数
- 学习循环触发次数
- 记忆检索命中率

日志分层：

- 业务日志
- 审计日志
- 调试日志

## 12. 实施边界与拆解建议

虽然目标是“全量实现”，但实现计划必须分阶段推进，否则风险过高。建议实施分为以下阶段：

1. 基础骨架：多模块、配置、公共模型、Spring Boot 启动
2. 核心闭环：LLM Gateway + AgentLoop + ToolRegistry + 基础 Memory
3. 多入口：CLI + REST API
4. 持久化记忆：MySQL 表结构与检索
5. 学习循环：经验采集、技能草稿、审核流程
6. 子智能体：并行任务编排
7. 消息网关：Telegram/Discord/Slack/微信
8. 可观测与安全加固

这不是缩 scope，而是实现顺序设计。最终目标仍然是完整框架。

## 13. 最小可交付定义

要认为首个可用版本成立，至少需要满足：

1. 可以通过 CLI 和 REST 发起对话
2. 可以切换多个 Provider
3. 可以执行至少一组内置工具
4. 可以在 MySQL 中保存会话与长期记忆
5. 可以在任务结束后生成技能草稿
6. 可以创建并运行子智能体完成简单并行任务

## 14. 决策摘要

### 已确认决策

1. 使用 Java 17
2. 使用 Maven 多模块
3. 使用 Spring Boot 全家桶
4. 使用 Spring AI 作为 LLM 基础层
5. 使用 MySQL 作为默认持久化数据库
6. 架构采用模块化单体
7. 实现范围包含记忆、学习循环、子智能体、CLI、REST、消息网关

### 关键设计结论

1. Spring AI 负责“模型接入”，Hermes 风格能力由项目自研
2. 记忆系统采用短期记忆 + 长期记忆 + 用户画像三层结构
3. 学习循环首版采用半自动技能启用机制
4. 工具系统必须内建权限与审计模型
5. 实现按阶段推进，但目标保持全量

## 15. 后续动作

下一步不是直接编码，而是基于本设计文档输出一份实现计划，明确：

1. 模块创建顺序
2. 每阶段交付物
3. 关键类清单
4. 依赖关系
5. 验证策略

该计划将用于后续开发执行。
