# Hermes 源码学习笔记

> 本文件是 Hermes / hermes Agent 项目的主学习笔记。后续所有阶段性源码分析、关键结论、迁移建议和重要对话上下文都优先记录在这里，避免多个 Markdown 文件分散导致不知道看哪个。

## 目录

- [0. 学习目标与背景](#0-学习目标与背景)
- [1. 项目整体地图](#1-项目整体地图)
- [2. Agent 主链路](#2-agent-主链路)
- [3. Memory 记忆系统](#3-memory-记忆系统)
- [4. 多智能体 / 子 Agent](#4-多智能体--子-agent)
- [5. Tool System 工具系统](#5-tool-system-工具系统)
- [6. Hook / 生命周期](#6-hook--生命周期)
- [7. 安全策略](#7-安全策略)
- [8. Cron / Scheduler](#8-cron--scheduler)
- [9. 工程目录设计](#9-工程目录设计)
- [10. 可迁移模块清单](#10-可迁移模块清单)
- [11. 我的 Agent 项目模板](#11-我的-agent-项目模板)
- [12. 架构图](#12-架构图)
- [13. 学习计划](#13-学习计划)
- [14. 优先掌握的 10 个能力点](#14-优先掌握的-10-个能力点)
- [15. 对话阶段记录](#15-对话阶段记录)

## 0. 学习目标与背景

### 核心结论

我的目标不是只看懂 Hermes 的代码细节，而是通过这个项目学习优秀 Agent 工程项目的设计思路，并判断哪些能力可以迁移到自己的业务项目中。

当前学习背景：

- 之前主要偏后端开发。
- 现在刚转向 Agent 应用开发。
- 希望在较短时间内成长为能解决实际业务问题、快速交付 Agent 应用的工程师。
- 学习重点是：业务落地、可迁移能力、工程结构、长期可维护性。

### 记录规则

- 后续每完成一个分析阶段，就把“结论版内容”写入对应章节。
- 不把所有探索过程和闲聊原样塞进笔记，只记录重要结论、关键源码、调用链路和迁移建议。
- 每章尽量包含：核心结论、关键源码、调用链路、为什么这样设计、业务迁移建议。
- 如果某一章特别长，仍优先写在本主笔记；只有源码大段摘录、超长 Mermaid 图、临时草稿才考虑附录文件。

## 1. 项目整体地图

### 核心结论

Hermes 不是一个单纯的后端服务，也不是只有一个聊天脚本。它更像一个“多入口 Agent 平台”：

- 入口层接收用户任务：CLI、TUI、Gateway、API、ACP。
- `AIAgent` 负责主执行循环。
- `model_tools.py` 和 `tools/registry.py` 负责工具调用。
- `agent/` 负责模型适配、记忆、上下文压缩、prompt、重试、成本统计等内部能力。
- `gateway/`、`cron/`、`plugins/`、`skills/` 把 Agent 变成可长期运行、可扩展、可自动化的生产系统。

CodeGraph 已初始化并索引：

- 文件数：1,495
- 符号节点：44,009
- 关系边：101,074

### 顶层目录结构

仓库外层：

```text
D:\Python_Project\Hermers
├─ hermes-agent/          # Hermes Agent 主项目
├─ 学习文档/              # 本学习笔记与原始学习材料
├─ config.yaml/json       # 本地运行配置
├─ chat/start 脚本        # 本地启动辅助脚本
└─ .codegraph/            # CodeGraph 索引
```

源码主体：

```text
hermes-agent/
├─ run_agent.py           # AIAgent 核心执行循环
├─ model_tools.py         # 工具调用调度层
├─ toolsets.py            # 工具集定义
├─ cli.py                 # 传统交互式 CLI
├─ hermes_cli/            # hermes 命令入口、子命令、配置、插件加载
├─ agent/                 # Agent 内部能力：模型适配、memory、压缩、prompt、重试等
├─ tools/                 # 工具实现与工具注册表
├─ gateway/               # Telegram/Discord/Slack/API 等消息网关
├─ tui_gateway/           # TUI 前端的 Python 后端
├─ ui-tui/                # React/Ink 终端 UI
├─ acp_adapter/           # ACP 协议入口，给 IDE/编辑器集成
├─ cron/                  # 定时任务调度
├─ plugins/               # 插件系统，memory/context/image 等扩展
├─ skills/                # 内置 skills
├─ optional-skills/       # 非默认启用的扩展 skills
├─ environments/          # RL/评测/Agent 环境
├─ web/                   # Web dashboard
├─ website/               # 文档站点
└─ tests/                 # 测试
```

### 核心模块表

| 模块 | 关键源码 | 层级 | 主要职责 | 学习重点 |
|---|---|---|---|---|
| Agent Runtime | `run_agent.py` | 框架层 | `AIAgent`，负责从用户输入到 LLM 调用、工具调用、最终响应的完整循环 | Agent 主循环、上下文压缩、工具调用、错误恢复 |
| Tool Orchestration | `model_tools.py` | 框架层 | `handle_function_call()`，统一接收模型 function call 并路由到工具 | 工具调用前后 hook、参数处理、错误包装 |
| Tool Registry | `tools/registry.py` | 框架层 | `ToolRegistry`，工具 schema 和 handler 注册中心 | 新增工具为什么只需注册 schema 和 handler |
| Tools | `tools/` | 能力层 / 基础设施层 | 文件、终端、浏览器、MCP、memory、cron、delegate 等工具实现 | 工具边界、权限、schema、结果格式 |
| CLI | `hermes_cli/main.py`, `cli.py` | 应用入口层 | `hermes` 命令、交互式聊天、配置、模型选择、工具配置 | 用户输入如何进入 Agent |
| Gateway | `gateway/run.py`, `gateway/session.py` | 应用入口层 | 多平台消息接入、会话路由、后台执行、平台响应 | 业务系统接入 Agent 的参考模板 |
| Memory | `agent/memory_manager.py`, `plugins/memory/` | Agent 能力层 | 统一管理 memory providers，读写记忆，上下文注入 | 长期记忆、用户画像、跨会话上下文 |
| Session Store | `hermes_state.py` | 基础设施层 | `SessionDB`，SQLite 会话、消息、搜索、token/cost 记录 | 对话持久化和可追溯性 |
| Model Adapters | `agent/transports/`, `agent/auxiliary_client.py` | 基础设施层 | OpenAI/Anthropic/Bedrock/Codex 等模型协议适配 | 多模型接入如何隔离 |
| Cron | `cron/jobs.py`, `cron/scheduler.py` | 业务自动化层 | 定时任务定义、触发、保存、执行 | 自动化运营、日报、巡检、定时分析 Agent |
| Plugins / Skills | `plugins/`, `skills/` | 扩展层 | 插件、skills、自我学习、上下文能力扩展 | 可迁移价值高，但要先理解主链路 |

### 关键代码入口

`pyproject.toml` 定义了三个主要命令入口：

| 命令 | 入口 | 用途 |
|---|---|---|
| `hermes` | `hermes_cli.main:main` | 主 CLI，用户最常用入口 |
| `hermes-agent` | `run_agent:main` | 直接运行 Agent |
| `hermes-acp` | `acp_adapter.entry:main` | ACP 协议集成入口 |

实际工程里还有几类入口：

| 场景 | 链路入口 |
|---|---|
| 交互式 CLI | `hermes_cli/main.py` -> `cli.py` |
| 单次 prompt | `hermes_cli/oneshot.py` |
| 消息平台 Bot | `gateway/run.py` |
| HTTP API Server | `gateway/platforms/api_server.py` |
| TUI | `ui-tui/` -> `tui_gateway/server.py` |
| ACP / IDE | `acp_adapter/entry.py` |

### 核心调用链路

从用户输入到结果返回，可以先按这条主链路理解：

```text
用户输入
  ↓
入口层：CLI / TUI / Gateway / API / ACP
  ↓
创建或复用 AIAgent
  ↓
AIAgent.run_conversation()
  ↓
构建 system prompt + conversation history + memory/context
  ↓
构建 LLM API 参数：messages + tools schema + model config
  ↓
调用模型
  ↓
模型返回：
  ├─ 普通文本 -> 保存会话 / 同步 memory / 返回用户
  └─ tool_calls -> 执行工具 -> 把 tool result 加回 messages -> 继续调用模型
```

结合源码的主干：

```text
CLI / Gateway / API
  ↓
AIAgent.run_conversation()
  ↓
_build_system_prompt()
  ↓
MemoryManager.on_turn_start()
MemoryManager.prefetch_all()
  ↓
_compress_context()
  ↓
_build_api_kwargs()
  ↓
_interruptible_api_call()
  ↓
模型返回 assistant_message
  ↓
如果有 tool_calls:
    _execute_tool_calls()
      ↓
    _invoke_tool()
      ↓
    model_tools.handle_function_call()
      ↓
    ToolRegistry.dispatch()
      ↓
    tools/*.py 里的具体 handler
      ↓
    tool result 作为 role=tool 消息追加
      ↓
    回到下一轮 LLM 调用
  ↓
如果没有 tool_calls:
    生成 final_response
    _persist_session()
    MemoryManager.sync_all()
    返回结果
```

### 分层理解

| 层级 | 包含模块 | 怎么理解 |
|---|---|---|
| 业务入口层 | `hermes_cli/`, `cli.py`, `gateway/`, `tui_gateway/`, `acp_adapter/`, `web/` | 用户从哪里来，结果往哪里回 |
| Agent 框架层 | `run_agent.py`, `model_tools.py`, `tools/registry.py`, `agent/`, `toolsets.py` | Agent 如何思考、调用模型、调用工具、管理上下文 |
| 基础设施层 | `hermes_state.py`, `hermes_logging.py`, `hermes_constants.py`, `tools/environments/`, `cron/`, `plugins/` | 存储、日志、配置、运行环境、调度、扩展机制 |

### 为什么这样设计

Hermes 的关键设计不是把所有逻辑都写进一个聊天函数，而是把“入口、Agent 主循环、工具、记忆、模型适配、平台接入”拆开：

- 入口层可替换：同一个 Agent 可以来自 CLI、聊天平台、HTTP API 或 IDE。
- 工具层可扩展：新增工具主要围绕 schema、handler、注册表，不必改 Agent 主循环。
- 模型层可切换：不同模型供应商通过 adapter / transport 适配。
- 状态可追踪：会话、消息、token、成本、日志都有持久化位置。
- 能长期运行：gateway、cron、plugins、skills 让它从“聊天脚本”变成“生产系统”。

### 业务迁移建议

如果迁移到自己的业务项目，最值得优先学习的是“入口层和 Agent 框架层分离”：

- 客服系统、内部平台、飞书/钉钉、HTTP API 都属于入口层。
- Agent 主循环不要散落在每个入口里。
- 工具层要统一注册、统一校验、统一日志、统一错误格式。
- 会话和记忆要和业务数据隔离，避免 Agent 上下文污染业务主库。

### 推荐阅读顺序

1. 先读项目说明和工程地图：`README.md`、`AGENTS.md`
2. 看入口如何创建 Agent：`hermes_cli/oneshot.py`、`cli.py`
3. 看核心 Agent：`run_agent.py`，重点先看 `AIAgent.__init__()` 和 `run_conversation()`
4. 看工具调用主干：`model_tools.py`、`tools/registry.py`
5. 看几个典型工具：`file_tools.py`、`terminal_tool.py`、`delegate_tool.py`
6. 看上下文和记忆：`agent/memory_manager.py`、`agent/context_compressor.py`
7. 看多入口生产化：`gateway/run.py`、`gateway/platforms/api_server.py`
8. 最后看自动化和扩展：`cron/`、`plugins/`、`skills/`

## 2. Agent 主链路

### 核心结论

`AIAgent` 把一次 Agent 任务组织成一个明确的生命周期：

```text
初始化 Agent
  -> 接收用户任务
  -> 准备会话、系统提示词、历史上下文、记忆上下文
  -> 进入 LLM 调用循环
  -> 根据模型输出决定：返回最终答案 / 执行工具 / 重试 / 压缩上下文 / 切换 fallback / 中断
  -> 持久化会话与同步记忆
  -> 清理资源并返回结果
```

它不是“调用一次 LLM 就结束”的简单封装，而是一个带状态、带预算、带工具、带恢复能力的执行控制器。

### 关键源码

| 生命周期阶段 | 关键源码 |
|---|---|
| Agent 初始化 | `run_agent.py::AIAgent.__init__()` |
| 一次任务主入口 | `run_agent.py::AIAgent.run_conversation()` |
| 构建系统提示词 | `run_agent.py::_build_system_prompt()` |
| 构建 LLM 请求 | `run_agent.py::_build_api_kwargs()` |
| 模型调用 | `run_agent.py::_interruptible_api_call()`、`_interruptible_streaming_api_call()` |
| 工具调用分发 | `run_agent.py::_execute_tool_calls()`、`_invoke_tool()` |
| 工具总调度 | `model_tools.py::handle_function_call()` |
| 会话持久化 | `run_agent.py::_persist_session()`、`hermes_state.py::SessionDB` |
| 记忆同步 | `agent/memory_manager.py::MemoryManager` |
| 中断与资源清理 | `interrupt()`、`clear_interrupt()`、`_cleanup_task_resources()`、`close()` |

### 生命周期拆解

#### 1. 初始化阶段

`AIAgent.__init__()` 接收大量参数，不只是模型名和 API Key，还包括：

- 模型与 provider：`model`、`provider`、`base_url`、`api_mode`
- 工具边界：`enabled_toolsets`、`disabled_toolsets`
- 会话身份：`session_id`、`platform`、`user_id`、`chat_id`、`thread_id`
- 回调：工具开始、工具完成、思考流、状态更新、澄清问题等 callback
- 上下文策略：`skip_context_files`、`skip_memory`、`prefill_messages`
- 执行预算：`max_iterations`、`iteration_budget`
- fallback 与凭证池：`fallback_model`、`credential_pool`

这说明 Hermes 把 Agent 当成“可运行的任务执行器”，而不是无状态函数。

#### 2. 任务接收阶段

一次任务从 `run_conversation(user_message, conversation_history, task_id, ...)` 进入。

它会先做准备工作：

- 安装安全 stdio，避免后台/daemon 输出异常导致崩溃。
- 给日志绑定 `session_id`，方便后续按会话查日志。
- 恢复 primary runtime，避免上轮 fallback 影响本轮。
- 清理用户输入里的非法字符和泄漏的 memory context。
- 生成 `effective_task_id`，用于隔离终端、浏览器、子 Agent 等工具运行环境。
- 重置本轮 retry 计数器、空响应计数器、非法工具计数器等。

这里的设计重点是：每一轮用户输入都是一个“可恢复、可追踪、可隔离”的任务。

#### 3. 上下文准备阶段

进入模型调用前，`AIAgent` 会组装这几类上下文：

- `conversation_history`：上一轮对话历史。
- 当前用户消息：追加到 `messages`。
- system prompt：通过 `_build_system_prompt()` 构建，并缓存到 session DB。
- memory 上下文：`MemoryManager.on_turn_start()` 和 `prefetch_all()`。
- plugin 上下文：`pre_llm_call` hook 可追加临时上下文。
- prefill messages：只在 API 请求时注入，不持久化。

一个很重要的细节：memory 和 plugin 的临时上下文默认注入到当前 user message，而不是改 system prompt。这样可以保持 system prompt 稳定，提高 prompt cache 命中率。

#### 4. LLM 调用循环

主循环条件大致是：

```text
api_call_count < max_iterations
并且 iteration_budget 还有剩余
或者允许一次 budget grace call
```

每一轮循环做这些事：

1. 检查是否被用户中断。
2. 消耗一次 iteration budget。
3. 处理 `/steer` 这类运行中追加指令。
4. 把内部 `messages` 转成 API 可接受的 `api_messages`。
5. 注入 system prompt、memory context、plugin context、prefill messages。
6. 对消息做安全修复：tool call JSON 修复、孤立 tool result 修复、非法 unicode 清理。
7. 构造 API 参数并调用模型。
8. 解析模型响应，决定下一步。

这就是 Agent 生命周期里的“心跳循环”。

#### 5. 决策阶段

模型返回后，`AIAgent` 会判断几类情况：

- 有最终文本且没有工具调用：准备结束并返回用户。
- 有 `tool_calls`：进入工具执行阶段。
- 输出被截断：尝试 continuation 或返回 partial。
- 空响应/ malformed response：重试或切换 fallback。
- 上下文过大：触发 `_compress_context()` 后重试。
- provider 报错：根据错误类型决定 retry、fallback、压缩、刷新凭证或终止。
- 用户中断：停止循环并返回 interrupted 状态。

这说明 Hermes 的 Agent 不只是“让模型决定一切”，而是在模型外面包了一层工程控制器，负责可靠性。

#### 6. 工具执行阶段

工具调用流程：

```text
assistant_message.tool_calls
  -> _execute_tool_calls()
  -> 判断是否可并发
  -> _execute_tool_calls_sequential() 或 _execute_tool_calls_concurrent()
  -> _invoke_tool()
  -> 内置特殊工具 / MemoryManager 工具 / delegate_task / handle_function_call()
  -> ToolRegistry.dispatch()
  -> 具体 tools/*.py handler
  -> tool result 追加为 role=tool 消息
  -> 回到下一轮 LLM 调用
```

工具执行前会做：

- interrupt 检查。
- pre_tool_call 类 hook 阻断检查。
- JSON 参数解析。
- 文件写入、patch、危险 terminal 命令前的 checkpoint。
- 工具开始/完成 callback。

工具执行后会把结果作为 `role=tool` 消息追加到 `messages`，再让模型继续推理。这就是 function calling 的标准闭环。

#### 7. 结束与持久化阶段

当模型不再调用工具、或者任务中断/失败/达到上限时，`AIAgent` 会：

- 生成 `final_response`。
- 调用 `_persist_session()` 保存会话消息。
- 更新 token、cost、usage 等统计。
- 触发 memory 同步，如 `_sync_external_memory_for_turn()`。
- 保存 session log / trajectory。
- 清理任务资源。
- 返回包含 `final_response`、`messages`、`api_calls`、`completed` 等字段的结果。

### 调用链路

```text
入口层：CLI / Gateway / API / TUI / ACP
  ↓
AIAgent.run_conversation()
  ↓
输入清理 + task_id + retry 状态初始化
  ↓
加载 conversation_history
  ↓
_build_system_prompt()
  ↓
MemoryManager.on_turn_start()
MemoryManager.prefetch_all()
  ↓
pre_llm_call hook
  ↓
while iteration budget remains:
    构建 api_messages
    _build_api_kwargs()
    pre_api_request hook
    _interruptible_streaming_api_call()
      或 _interruptible_api_call()
    post_api_request hook
    normalize_response()
    if tool_calls:
        校验工具名和 JSON 参数
        _execute_tool_calls()
        append role=tool results
        continue
    else:
        final_response = assistant content
        break
  ↓
_persist_session()
_sync_external_memory_for_turn()
_cleanup_task_resources()
  ↓
返回结果
```

### 为什么这样设计

普通后端接口通常是：

```text
请求 -> 业务逻辑 -> 数据库 / 第三方 API -> 响应
```

而 Agent 服务更像：

```text
请求 -> 模型决策 -> 工具执行 -> 观察结果 -> 再决策 -> 再执行 -> 直到完成
```

因此 Hermes 需要额外处理：

- 多轮工具循环，而不是一次函数调用。
- 不可靠模型输出，例如错工具名、坏 JSON、空响应、截断响应。
- 长上下文增长，需要压缩。
- 模型供应商不稳定，需要 retry、fallback、凭证刷新。
- 工具有副作用，需要 checkpoint、权限、hook、审计。
- 对话要长期运行，需要 session、memory、cost、日志。

这就是 Agent 工程和普通后端工程最大的不同：Agent 的核心不是 CRUD，而是“控制一个不完全可靠的智能决策循环”。

### 业务迁移建议

如果在自己的业务项目里迁移这个设计，最小可复用思想是：

1. 设计一个 `AgentRunner` 或 `AgentService`，统一承载生命周期。
2. 入口层只负责把用户请求转成 `run_task()`，不要把 Agent loop 写进 Controller。
3. 每次任务都要有 `task_id`、`session_id`、`user_id`，便于隔离和追踪。
4. 工具调用必须统一通过 registry / dispatcher，不要让模型直接调用业务函数。
5. 工具结果统一追加回上下文，让模型基于观察结果继续决策。
6. 必须设计 retry、fallback、interrupt、max_iterations，防止 Agent 跑飞。
7. 会话、记忆、业务数据要分层保存，避免把 Agent 上下文污染业务主库。

对业务场景的启发：

- 客服 Agent：生命周期里要有用户身份、会话历史、知识库检索、工单工具、人工转接条件。
- 数据分析 Agent：工具阶段会频繁调用 SQL、Python、图表生成，因此必须有工具权限和结果压缩。
- 自动化运营 Agent：需要 `task_id`、cron、失败重试、执行日志和通知渠道。
- 内部知识库 Agent：关键是 memory/context 注入和 session_search，不一定需要大量写操作工具。
- 定时任务 Agent：生命周期不是由用户消息触发，而是由 scheduler 触发，但进入 Agent 后仍走同一套 `run_conversation()`。

### `run_agent.py` 学习路线

`run_agent.py` 是 Hermes 里最值得系统学习的文件。它不是一个简单的“调用 LLM 的脚本”，而是一个完整的 Agent Runtime：负责装配模型、上下文、工具、回调、Hook、记忆、持久化、重试、fallback、中断和收尾。

这一节的学习目标不是逐行背代码，而是形成一个可以迁移到自己业务项目里的 Agent 主运行框架。

#### 渐进式阅读路线

| 课次 | 学什么 | 关键源码 | 学习目标 |
|---|---|---|---|
| 第一课 | Runtime 装配 | `AIAgent.__init__()` | 理解 Agent 运行前需要装配哪些能力：模型、工具、回调、session、memory、fallback |
| 第二课 | 主循环 | `run_conversation()` | 理解一次用户任务如何经过 LLM 决策、工具调用、工具结果回填，直到最终回答 |
| 第三课 | 生产脏情况 | `_install_safe_stdio()`、`_invoke_tool()`、`_persist_session()`、`_compress_context()`、`_try_activate_fallback()` 等 | 逐个理解生产环境里模型、工具、网络、上下文、会话可能出什么问题，以及 Hermes 怎么兜底 |
| 第四课 | 业务迁移 | 从 Hermes 抽象出 `AgentRunner` 模板 | 把 Hermes 的工程思想迁移到客服、数据分析、运营自动化、知识库等业务 Agent |

#### 这一节应该怎么学

先看大结构，再看关键函数，不要被长函数吓住：

```text
AIAgent.__init__()
  -> 装配 Runtime 能力

run_conversation()
  -> 跑一次完整任务

_execute_tool_calls() / _invoke_tool()
  -> 把模型 tool call 变成真实工具执行

_persist_session()
  -> 任何退出路径都尽量保存轨迹

_compress_context() / fallback / interrupt
  -> 处理长任务中的生产脏情况
```

学习重点可以概括成四句话：

1. `__init__()` 解决“Agent 运行前要准备什么”。
2. `run_conversation()` 解决“Agent 如何一轮轮决策并完成任务”。
3. 生产脏情况专题解决“真实业务里 Agent 怎么不崩、不乱调工具、不丢轨迹”。
4. 迁移模板解决“我自己的项目应该怎么拆模块，而不是复制一个超大文件”。

### 第一课：`AIAgent.__init__()` Runtime 装配

`AIAgent.__init__()` 的本质是“装配一个可运行的 Agent Runtime”。它做的不是简单保存参数，而是把 Agent 运行所需的模型、工具、上下文、记忆、会话、容错和可观测能力全部组装起来。

#### 初始化装配区

| 区域 | 源码范围 | 做什么 | 值得学习的点 |
|---|---|---|---|
| 基础运行参数 | `run_agent.py:833-980` | 保存 model、provider、platform、user/chat/thread、toolsets、callbacks 等 | Agent 初始化不只需要模型，还需要身份、入口、工具边界、回调 |
| API mode 自动识别 | `run_agent.py:975-1058` | 根据 provider/base_url/model 判断走 chat completions、Codex Responses、Anthropic Messages、Bedrock Converse | 多模型项目不要把协议写死，应该有协议路由层 |
| 回调和中断状态 | `run_agent.py:1068-1116` | 保存工具、思考流、状态、step callback，并初始化 interrupt、steer、子 Agent 状态 | 生产 Agent 必须支持运行中打断、追加指导、跨平台状态通知 |
| 请求策略 | `run_agent.py:1118-1183` | provider routing、工具过滤、max_tokens、reasoning、prompt caching、iteration budget、activity tracking | Agent 是长任务系统，需要预算、心跳、缓存、请求策略 |
| 日志与流式状态 | `run_agent.py:1184-1230` | 初始化日志、quiet mode、stream callback、session message override、图片 fallback cache | CLI/Gateway/TUI 不同入口需要不同输出策略 |
| LLM client 构建 | `run_agent.py:1231-1442` | 根据 api_mode 创建 Anthropic、Bedrock 或 OpenAI-compatible client | provider 接入要集中处理认证、headers、timeout、base_url |
| fallback chain | `run_agent.py:1444-1467` | 保存备用 provider/model 列表 | 业务 Agent 不能只依赖一个模型供应商 |
| 工具面装配 | `run_agent.py:1469-1498` | 读取工具定义，形成 `self.tools` 和 `self.valid_tool_names` | 工具 schema 和可用工具名要在初始化时明确 |
| 会话与本地状态 | `run_agent.py:1518-1581` | 生成 session_id、session log、SessionDB、TodoStore、checkpoint manager | 每个 Agent run 都要可追踪、可恢复 |
| Memory / Context / Compression | `run_agent.py:1583-1956` | 读取 memory config，初始化 MemoryManager，选择 context engine，初始化 compressor | 长上下文和长期记忆是 Agent 工程的核心基础设施 |
| 成本与 runtime 快照 | `run_agent.py:1958-2046` | token/cost 计数、Ollama context、compression feasibility、primary runtime snapshot | 为 usage 统计、模型切换、fallback 后恢复做准备 |

#### 属性应该怎么分组理解

`AIAgent` 的属性很多，不建议逐个死记。更好的方式是按“Agent 运行时能力”分组：

| 属性类别 | 代表属性 | 负责什么 | 业务项目迁移理解 |
|---|---|---|---|
| 模型与协议 | `model`、`provider`、`base_url`、`api_mode`、`client` | 决定调用哪个模型、走哪种 API 协议 | 第三方 LLM 服务客户端和协议适配层 |
| 任务与循环控制 | `max_iterations`、`iteration_budget`、`tool_delay`、`_api_call_count` | 控制一次任务最多跑多少轮、工具调用节奏 | 防止 Agent 无限循环，方便任务追踪 |
| 用户与会话身份 | `session_id`、`platform`、`_user_id`、`_chat_id`、`_thread_id` | 标识这次运行属于哪个用户、会话、渠道 | 客服、企业内部 Agent 必须做身份隔离和审计 |
| 工具系统 | `tools`、`valid_tool_names`、`enabled_toolsets`、`_current_tool` | 保存工具 schema、工具白名单、工具执行状态 | 工具层要可注册、可限制、可观测 |
| 记忆与上下文 | `_memory_store`、`_memory_manager`、`context_compressor` | 管理长期记忆、用户画像、上下文压缩 | 业务 Agent 不只是一次请求响应，还要有上下文连续性 |
| 输出与事件 | `tool_progress_callback`、`status_callback`、`stream_delta_callback` | 把 Agent 内部事件通知给 CLI、TUI、Gateway、API | Agent 核心不绑定具体 UI，外部入口自己决定怎么展示 |
| 可靠性 | `_fallback_chain`、`_credential_pool` | 模型失败、额度问题、供应商异常时切备用模型或凭证 | 生产系统需要降级和恢复 |
| 人工介入 | `_interrupt_requested`、`_pending_steer`、`_active_children` | 支持用户中断、追加指令、子 Agent 管理 | 长任务 Agent 必须能停、能改方向、能管并发子任务 |
| 日志与成本 | `session_log_file`、`session_tokens_*`、`total_*_cost` | 记录轨迹、token、成本和调试日志 | 用于审计、复盘、计费、问题定位 |

一句话理解：`AIAgent` 不是一个“调用 LLM 的函数”，而是一个“Agent Runtime”。

#### callback、hook、生命周期的关系

这三个概念容易混：

| 概念 | 白话解释 | 谁注册 | 主要用途 | 是否通常改变主流程 |
|---|---|---|---|---|
| lifecycle event | Agent 运行到某个阶段 | 系统定义 | 表达阶段，比如任务开始、LLM 前、工具前、任务结束 | 本身不改变 |
| callback | Agent 到某个阶段时通知外部 | CLI/TUI/API 创建 Agent 时传入 | 展示进度、流式输出、询问用户、审计记录 | 通常不改变，偏通知 |
| hook | 系统在固定阶段开放扩展插槽 | 插件或业务策略注册 | 注入上下文、拦截工具、审计、安全策略 | 可以改变或拦截 |

关系是：

```text
生命周期阶段
  ├─ 触发 callback：通知 UI / 平台 / 用户
  └─ 触发 hook：让插件 / 安全策略 / 业务模块参与或拦截
```

Hermes 里的分工：

| 生命周期点 | Hermes 实现 | 类型 | 作用 |
|---|---|---|---|
| 新 session 创建 | `invoke_hook("on_session_start", ...)` | hook | 插件初始化 session 级状态 |
| LLM 调用前 | `invoke_hook("pre_llm_call", ...)` | hook | 插件返回上下文，注入当前 user message |
| API 请求前 | `invoke_hook("pre_api_request", ...)` | hook | 记录请求元数据、审计、指标 |
| API 请求后 | `invoke_hook("post_api_request", ...)` | hook | 记录耗时、usage、finish_reason、工具数量 |
| 工具调用前 | `get_pre_tool_call_block_message()` -> `pre_tool_call` | hook | 安全策略、权限控制、审批拦截，可返回 block |
| 每轮 Agent 循环 | `step_callback(api_call_count, prev_tools)` | callback | 给 Gateway/UI 发 agent step 事件 |
| 状态变化 | `status_callback("lifecycle"/"warn", text)` | callback | 给用户展示状态或警告 |
| 流式文本 | `stream_delta_callback(text)` | callback | 前端/终端逐段显示模型回答 |
| 工具开始/结束 | `tool_progress_callback`、`tool_start_callback`、`tool_complete_callback` | callback | 展示工具进度，记录工具调用明细 |

### 第二课：`run_conversation()` 主循环

`run_conversation()` 是 Hermes Agent 真正“活起来”的地方。`__init__()` 负责把零件装好，`run_conversation()` 负责把这些零件按一次用户任务串起来运行。

#### 函数签名和返回值

```python
def run_conversation(
    self,
    user_message: str,
    system_message: str = None,
    conversation_history: List[Dict[str, Any]] = None,
    task_id: str = None,
    stream_callback: Optional[callable] = None,
    persist_user_message: Optional[str] = None,
) -> Dict[str, Any]:
```

| 参数 | 作用 | 业务项目理解 |
|---|---|---|
| `user_message` | 当前用户输入，真正给 Agent 执行的任务 | 一次用户请求或任务指令 |
| `system_message` | 可选系统提示词 | 当前场景临时覆写 Agent 行为 |
| `conversation_history` | 历史消息 | 多轮会话上下文 |
| `task_id` | 当前任务 ID | 隔离工具环境、浏览器、VM、子任务 |
| `stream_callback` | 本次调用额外的流式输出回调 | TTS 或临时流式消费者 |
| `persist_user_message` | 保存到历史里的干净用户消息 | API 注入了内部前缀时，用干净文本入库 |

返回值不是单纯字符串，而是完整运行结果：

```text
final_response
messages
api_calls
completed / partial / interrupted
model / provider / base_url
token usage / cost
last_reasoning
```

这说明 Hermes 把 Agent 调用看成“可观测任务”，不是普通函数返回。

#### 主链路总览

```text
run_conversation(user_message)
  1. 清理输入、恢复 primary runtime、准备 task_id
  2. 重置本轮 retry / interrupt / budget 状态
  3. 加载 conversation_history，追加当前 user message
  4. 构建或复用 system prompt
  5. 触发 on_session_start hook
  6. 预检查上下文长度，必要时压缩
  7. 触发 pre_llm_call hook，注入 memory/plugin context
  8. 进入 while 主循环
      8.1 检查中断、消耗 iteration budget
      8.2 触发 step_callback
      8.3 构建 api_messages
      8.4 注入 system prompt、prefill、memory context
      8.5 清理/修复 tool_calls 和消息格式
      8.6 触发 pre_api_request hook
      8.7 调用 LLM，优先走 streaming
      8.8 校验 response，处理 retry / fallback / compression
      8.9 触发 post_api_request hook
      8.10 解析 assistant_message
      8.11 如果有 tool_calls：校验工具名和 JSON 参数，执行工具，追加 tool result，继续循环
      8.12 如果没有 tool_calls：得到 final_response，跳出循环
  9. 超过 iteration budget 时请求模型总结
  10. 保存 trajectory、session、token/cost
  11. 触发 post_llm_call / on_session_end hook
  12. 同步外部 memory，清理 interrupt / stream callback
  13. 返回 result dict
```

#### 主循环核心伪代码

```python
while not done and budget_remaining:
    api_messages = build_messages(history, memory, system_prompt)
    response = call_llm(api_messages, tools)
    assistant = parse_response(response)

    if assistant.tool_calls:
        validate_tool_calls(assistant.tool_calls)
        tool_results = execute_tools(assistant.tool_calls)
        messages.append(assistant)
        messages.extend(tool_results)
        continue

    final_response = assistant.content
    break
```

Hermes 的代码很长，不是因为主逻辑复杂，而是因为它把生产系统里会遇到的各种脏情况都包进去了：模型返回空、工具名幻觉、JSON 参数坏掉、上下文太长、流断开、429 限流、401 凭证过期、provider 返回 malformed response、用户中断、fallback 切换、记忆同步等。

#### 每个阶段的重点

| 阶段 | 源码位置 | 做什么 | 值得学习的设计 |
|---|---|---|---|
| 输入清理 | `run_agent.py:9220-9255` | 安装安全 stdio、恢复 primary runtime、清理 surrogate 和泄漏的 memory context | 不信任外部输入，包括用户复制来的奇怪字符和历史污染 |
| 本轮状态初始化 | `run_agent.py:9256-9295` | 设置 `task_id`、重置 retry 计数、中断状态、iteration budget | 每一轮任务必须有干净的运行状态 |
| 消息初始化 | `run_agent.py:9310-9365` | 复制历史、恢复 todo、追加当前 user message | 不直接修改调用方传进来的 history |
| system prompt 缓存 | `run_agent.py:9367-9415` | 首轮构建 system prompt，续聊复用 DB 里的 prompt | 稳定 prompt 前缀有利于 prompt cache |
| 会话开始 hook | `run_agent.py:9385-9398` | 触发 `on_session_start` | 插件可以初始化 session 级状态 |
| 上下文预压缩 | `run_agent.py:9418-9470` | 进主循环前先估算 token，太长就压缩 | 避免等 API 报错后再补救 |
| LLM 前 hook | `run_agent.py:9477-9511` | 触发 `pre_llm_call`，收集插件上下文 | memory/plugin context 注入 user message，不改 system prompt |
| 主循环控制 | `run_agent.py:9520-9600` | 检查 interrupt、消耗 budget、触发 `step_callback` | 长任务要能停止、计步、限轮 |
| 构建 API 消息 | `run_agent.py:9640-9820` | 注入 memory context、system prompt、prefill，清理消息格式 | API 请求消息和内部历史分离，避免污染持久化 |
| API 请求 hook | `run_agent.py:9924-9942` | 触发 `pre_api_request` | 适合审计、指标、限流 |
| 调用 LLM | `run_agent.py:9950-10020` | 优先 streaming，失败时降级 | streaming 不只是 UI，也用于健康检查和中断响应 |
| 响应校验与重试 | `run_agent.py:10060-11550` | 处理 invalid response、length、429、401、413、context overflow、fallback | 生产 Agent 最复杂也最值得学的可靠性层 |
| API 后 hook | `run_agent.py:11615-11635` | 触发 `post_api_request` | 记录耗时、usage、finish_reason、工具数量 |
| 工具调用分支 | `run_agent.py:11720-12070` | 校验工具名、JSON 参数、去重、执行工具 | 不直接相信模型生成的 tool call |
| 最终回答分支 | `run_agent.py:12080-12440` | 无工具调用时得到 final response，并处理空响应恢复 | Agent 不是拿到文本就结束，还要处理模型沉默、reasoning-only 等异常 |
| 结束与持久化 | `run_agent.py:12480-12680` | 保存 trajectory/session、统计退出原因、触发 hook、同步 memory | 每次运行都可审计、可复盘、可恢复 |

### 第三课：生产脏情况的函数级处理

这一课是 `run_agent.py` 最有生产价值的部分。Demo 级 Agent 通常只实现“模型返回工具调用 -> 执行工具 -> 再问模型”，但生产级 Agent 的难点是：模型不稳定、网络不稳定、工具有副作用、上下文会爆、用户会中断、状态要可恢复。

下面用统一的函数级专题卡片来学习。

#### 函数级专题卡片 1：输入输出边界防御

| 项 | 内容 |
|---|---|
| 问题场景 | 用户输入、历史消息、stdout/stderr 都来自 Agent 外部世界，可能包含非法字符、泄漏上下文或断开的输出管道 |
| 触发位置 | `run_conversation()` 刚开始，进入主循环之前 |
| 关键函数 | `_install_safe_stdio()`、`_sanitize_surrogates()`、`_sanitize_messages_surrogates()`、`sanitize_context()` |
| 源码锚点 | `run_agent.py:206`、`run_agent.py:390`、`run_agent.py:438`、`agent/memory_manager.py:58` |

处理流程：

```text
进入 run_conversation
  -> _install_safe_stdio()
      -> 包装 sys.stdout / sys.stderr
      -> print/write/flush 失败时不让 Agent 崩溃
  -> _sanitize_surrogates(user_message)
      -> 替换非法 Unicode surrogate 为 U+FFFD
  -> sanitize_context(user_message)
      -> 删除泄漏的 <memory-context>...</memory-context>
```

为什么这样设计：

- Agent 可能运行在 Docker、systemd、daemon、TUI、Gateway 或子线程里，stdout/stderr 断开时，普通 `print()` 也可能抛异常。
- 用户从 Word、网页、企业 IM 复制内容时，可能带入非法 Unicode surrogate，导致 `json.dumps()` 或 SDK 请求失败。
- Memory context 是临时注入给模型看的，不应该被当成下一轮真实用户输入。

业务迁移建议：

- 所有进入 Agent 的文本都做统一清洗。
- 临时注入给模型的上下文必须有边界标记，并在持久化或恢复历史前清理。
- 日志输出失败不应该让主任务失败；日志是辅助能力，不是主业务链路。

#### 函数级专题卡片 2：工具白名单和工具名幻觉修复

| 项 | 内容 |
|---|---|
| 问题场景 | 模型可能调用不存在的工具，或者把工具名拼错 |
| 触发位置 | 模型返回 `assistant_message.tool_calls` 后、工具执行前 |
| 关键函数/属性 | `get_tool_definitions()`、`self.valid_tool_names`、`_repair_tool_call()` |
| 源码锚点 | `run_agent.py:1469-1498`、`run_agent.py:11720-11780` |

处理流程：

```text
__init__
  -> get_tool_definitions(...)
  -> self.tools = 给模型看的工具 schema
  -> self.valid_tool_names = 运行时允许执行的工具名集合

run_conversation 收到 tool_calls
  -> 检查 tc.function.name 是否在 valid_tool_names
  -> 不在：尝试 _repair_tool_call()
  -> 仍不在：追加 role=tool 的错误结果
  -> continue，让模型下一轮自我纠正
```

为什么这样设计：

- Function calling schema 只能“提示模型有哪些工具”，不能保证模型一定不幻觉。
- 工具名白名单是运行时安全边界：模型生成了调用意图，不等于系统允许执行。
- 把错误作为 tool result 反馈给模型，比直接终止更有用，因为模型有机会自修复。

业务迁移建议：

- 工具系统至少要分成 `tool_schemas` 和 `allowed_tool_names` 两层。
- 不要把模型输出的工具名直接映射到业务函数。
- 对客服、订单、退款、数据库写入类工具，白名单必须结合用户权限和租户边界。

#### 函数级专题卡片 3：JSON 参数校验和截断保护

| 项 | 内容 |
|---|---|
| 问题场景 | 模型生成的工具参数可能不是合法 JSON，或者被 max tokens 截断 |
| 触发位置 | 工具名校验通过后、工具执行前 |
| 关键变量/函数 | `invalid_json_args`、`json.loads()`、`_invalid_json_retries` |
| 源码锚点 | `run_agent.py:11780-11950` |

处理流程：

```text
遍历 tool_calls
  -> arguments 是 dict/list：json.dumps() 标准化
  -> arguments 为空：转成 "{}"
  -> arguments 不是字符串：转成字符串
  -> json.loads(arguments)
      -> 成功：继续
      -> 失败：记录 invalid_json_args
  -> 如果参数不像完整 JSON 结尾：判定为截断，拒绝执行
  -> 非截断坏 JSON：重试或注入 tool error 让模型修复
```

为什么这样设计：

- 坏 JSON 直接进入工具执行，会把错误从“模型输出错误”升级成“业务副作用错误”。
- 截断参数尤其危险，比如文件写入、shell 命令、API 调用参数只生成了一半。
- 用 tool error 反馈给模型，可以保持 role alternation 正确，也能让模型自己修参数。

业务迁移建议：

- 不要只依赖 function calling schema，运行时仍要做 JSON parse 和 schema validate。
- 有副作用工具还要做业务字段校验：必填、枚举、金额范围、租户 ID、权限、危险参数。
- 截断的工具调用宁愿失败，也不能猜着执行。

#### 函数级专题卡片 4：`pre_tool_call` Hook 和 `_invoke_tool()`

| 项 | 内容 |
|---|---|
| 问题场景 | 工具名和参数都合法，但业务安全策略可能不允许执行 |
| 触发位置 | `_invoke_tool()` 开头，真正 dispatch 工具之前 |
| 关键函数 | `_invoke_tool()`、`get_pre_tool_call_block_message()`、`invoke_hook("pre_tool_call")` |
| 源码锚点 | `run_agent.py:8230-8310`、`hermes_cli/plugins.py:1071`、`model_tools.py:494` |

处理流程：

```text
_invoke_tool(function_name, function_args)
  -> get_pre_tool_call_block_message(...)
      -> invoke_hook("pre_tool_call", tool_name, args, task_id, session_id, tool_call_id)
      -> 插件可返回 {"action": "block", "message": "..."}
  -> 如果 block：返回 {"error": block_message}
  -> 如果放行：处理 agent-level tools 或交给 handle_function_call()
```

为什么这样设计：

- 工具白名单只能说明“这个工具存在”，不能说明“这次调用安全”。
- Hook 让安全策略、审批、限流、审计可以独立于工具实现扩展。
- block 结果作为工具错误返回给模型，模型可以基于被拒原因继续规划。

业务迁移建议：

- 所有有副作用工具都要走 `pre_tool_call`：shell、代码执行、文件写入、发消息、退款、修改数据库、调用外部业务系统。
- 安全策略不要散落在每个工具里，应该有统一入口。
- 审批型工具可以在 hook 里返回 pending/blocked 状态，保持主循环可解释。

#### 函数级专题卡片 5：会话持久化和防重复写入

| 项 | 内容 |
|---|---|
| 问题场景 | Agent 长任务可能中断、失败、partial、fallback、压缩，不能只在成功时保存 |
| 触发位置 | 多个 early return、错误路径、正常结束路径 |
| 关键函数 | `_persist_session()`、`_save_session_log()`、`_flush_messages_to_session_db()`、`_apply_persist_user_message_override()` |
| 源码锚点 | `run_agent.py:3345`、`run_agent.py:3363`、`run_agent.py:3373`、`run_agent.py:3904` |

处理流程：

```text
_persist_session(messages)
  -> _apply_persist_user_message_override()
      -> 把 API-only 用户消息替换成适合入库的干净版本
  -> _save_session_log()
      -> 写完整 JSON session log，便于排查和恢复
  -> _flush_messages_to_session_db()
      -> 写 SQLite SessionDB
      -> 使用 _last_flushed_db_idx 避免重复写入
```

为什么这样设计：

- Agent 不一定“成功才有价值”；失败轨迹、工具结果、异常退出原因同样是复盘和改进依据。
- JSON log 保存 raw session，适合排查；SQLite 保存结构化消息，适合搜索、resume、insights、成本统计。
- `_persist_session()` 会被多个路径调用，必须防重复写入。

业务迁移建议：

- 至少保存 `messages`、`tool_calls`、`run_state`、`usage/cost`、`exit_reason`。
- 保存策略要覆盖成功、失败、中断、partial，而不是只覆盖 happy path。
- 日志存储和业务主库分层，避免 Agent 上下文污染业务数据。

#### 函数级专题卡片 6：上下文压缩和 preflight compression

| 项 | 内容 |
|---|---|
| 问题场景 | 会话历史、工具结果、工具 schema 叠加后超过模型上下文窗口 |
| 触发位置 | 进入主循环前、API 报 context/payload too large 后、工具结果追加后 |
| 关键函数 | `_compress_context()`、`estimate_request_tokens_rough()`、`context_compressor.should_compress()` |
| 源码锚点 | `run_agent.py:8074`、`run_agent.py:9418-9470`、`run_agent.py:11100-11350`、`agent/context_compressor.py` |

处理流程：

```text
主循环前
  -> 粗估 messages + system_prompt + tools token
  -> 超过阈值：_compress_context()

API 报 context overflow / 413
  -> classify_api_error()
  -> 调整 context_length 或 max output tokens
  -> _compress_context()
  -> 重新进入 API 调用

工具执行后
  -> 根据真实 prompt tokens 或粗估 token 判断 should_compress()
  -> 必要时压缩后继续下一轮
```

为什么这样设计：

- Agent 的上下文增长不是线性的；工具 schema 和工具结果会快速撑爆窗口。
- 等 API 报错后再处理成本更高，preflight compression 可以提前避险。
- 压缩会改变 session 形态，所以要配合持久化和 system prompt 缓存失效处理。

业务迁移建议：

- 早期项目可以先做简单摘要压缩，但必须预留 `ContextManager`。
- 工具结果尤其要做预算控制，大结果应存外部文件或对象存储，给模型摘要/引用。
- 压缩后要记录“压缩发生过什么”，否则复盘时会看不懂上下文变化。

#### 函数级专题卡片 7：API 稳定性、streaming、retry、fallback、credential recovery

| 项 | 内容 |
|---|---|
| 问题场景 | LLM provider 可能限流、断流、返回 malformed response、认证过期、上游超时 |
| 触发位置 | 每次 API 调用前后和异常处理分支 |
| 关键函数 | `_interruptible_streaming_api_call()`、`_try_activate_fallback()`、`_recover_with_credential_pool()`、`_cleanup_dead_connections()` |
| 源码锚点 | `run_agent.py:5150`、`run_agent.py:5641`、`run_agent.py:5992`、`run_agent.py:6834`、`run_agent.py:10060-11550` |

处理流程：

```text
API 调用前
  -> 清理死连接
  -> 构建 api_kwargs
  -> pre_api_request hook

API 调用中
  -> 优先 streaming
  -> streaming 即使没有 UI 消费者，也用于健康检查和超时检测

API 失败
  -> validate response / classify error
  -> 认证错误：尝试刷新凭证
  -> rate limit：credential pool / fallback / Retry-After backoff
  -> context/payload：压缩或降低输出上限
  -> provider 异常：try fallback
```

为什么这样设计：

- Agent 主循环里任何一次 API 调用失败，都可能发生在工具执行中间，不能简单抛异常丢掉任务。
- streaming 不只是“打字机效果”，也是长连接健康检查和中断响应机制。
- fallback 应该是 Runtime 策略，不是 catch 里临时换个模型名。

业务迁移建议：

- LLM 调用层要有错误分类，不要把所有异常都当成 “retry 一下”。
- 至少区分：认证、限流、余额、上下文过长、上游超时、响应结构错误。
- 生产业务最好配置 fallback model/provider，并记录每次切换原因。

#### 函数级专题卡片 8：人工控制：`interrupt()`、`steer()`、`_drain_pending_steer()`

| 项 | 内容 |
|---|---|
| 问题场景 | Agent 任务很长，用户可能想停止、改方向、追加指导 |
| 触发位置 | Gateway/CLI/TUI 用户操作，主循环和工具执行过程中轮询 |
| 关键函数 | `interrupt()`、`clear_interrupt()`、`steer()`、`_drain_pending_steer()` |
| 源码锚点 | `run_agent.py:3970`、`run_agent.py:4038`、`run_agent.py:4071`、`run_agent.py:4107` |

处理流程：

```text
interrupt()
  -> 设置 _interrupt_requested
  -> 主循环、API 等待、retry sleep、工具执行等待中检测
  -> 尽量保存 session 后退出

steer(text)
  -> 不打断当前工具或 API
  -> 把用户追加指导放入 _pending_steer
  -> _drain_pending_steer() 在合适时机注入最近的 tool result
  -> 下一轮模型能看到这段指导
```

为什么这样设计：

- `interrupt` 是硬停止，适合用户取消任务。
- `steer` 是软介入，适合用户说“继续，但换个方向”。
- 把 steer 注入 tool result，而不是随便插入 user message，是为了维护消息角色顺序，避免 provider 拒绝请求。

业务迁移建议：

- 长任务 Agent 必须支持中断，否则用户体验很差，也容易浪费模型成本。
- “追加指导”和“停止任务”应该分成两个能力，不要混在一起。
- 所有 sleep/backoff/工具等待都要可中断，不能只在主循环顶部检查。

### 第四课：可迁移到业务项目的 Agent Runner 模板

不建议直接照搬 `run_agent.py` 这个大文件。更适合把它拆成业务项目可维护的模块。

#### 推荐模块拆分

```text
agent_runner.py        # 主生命周期：run_task / run_conversation
action_loop.py         # LLM -> tool -> result -> LLM 的循环控制
llm_client.py          # provider adapter、api_kwargs、streaming、retry
context_manager.py     # system prompt、history、memory、compression
tool_registry.py       # tool schema、allowed names、tool metadata
tool_executor.py       # JSON 校验、pre_tool_call、dispatch、结果包装
session_store.py       # messages、tool_calls、usage、exit_reason 持久化
recovery_policy.py     # error classify、fallback、credential recovery
lifecycle_hooks.py     # before/after llm/tool/run hooks
callbacks.py           # status、stream、tool progress、clarify 等 UI 事件
safety_policy.py       # 权限、审批、危险操作拦截
```

#### 最小主循环模板

```python
def run_agent(user_message, history):
    messages = history + [{"role": "user", "content": user_message}]

    for step in range(max_iterations):
        callbacks.on_step(step)

        api_messages = context_manager.build(messages)
        response = llm_client.call(api_messages, tools=tool_registry.schemas())
        assistant = parse_response(response)

        if assistant.tool_calls:
            messages.append(assistant.to_message())

            for call in assistant.tool_calls:
                tool_registry.assert_allowed(call.name)
                args = tool_executor.validate_args(call)
                safety_policy.pre_tool_call(call.name, args)
                result = tool_executor.execute(call.name, args)
                messages.append(result.to_tool_message())

            session_store.save_checkpoint(messages)
            continue

        messages.append(assistant.to_message())
        session_store.save_final(messages, assistant.content)
        return assistant.content

    return summarise_or_fail(messages)
```

#### 迁移优先级

| 优先级 | 能力 | 为什么优先 |
|---|---|---|
| P0 | 工具白名单、JSON 参数校验、最大轮次 | 防止模型乱调工具和无限循环，是安全底线 |
| P0 | session persistence | 长任务失败也能复盘，避免问题不可追踪 |
| P1 | callback / status / stream | 用户能看到 Agent 在做什么，体验提升明显 |
| P1 | pre_tool_call hook | 高危工具、业务写操作必须可拦截 |
| P1 | retry / fallback | provider 不稳定时系统还能完成任务 |
| P2 | context compression | 对长会话、知识库、数据分析 Agent 很关键 |
| P2 | interrupt / steer | 提升长任务可控性，适合复杂业务 Agent |

### 本节复盘 checklist

学完 `run_agent.py`，至少应该能回答这些问题：

- `AIAgent.__init__()` 装配了哪些能力？哪些是模型相关，哪些是工具相关，哪些是会话和可靠性相关？
- `run_conversation()` 的主循环为什么不是“一次 LLM 调用”，而是 LLM 和工具的多轮闭环？
- `messages` 和 `api_messages` 为什么要分离？哪些上下文只应该 API-call-time 注入？
- `valid_tool_names` 如何防止模型幻觉工具？为什么工具 schema 不等于执行权限？
- Hermes 如何处理坏 JSON、截断 tool arguments、空响应、reasoning-only 响应？
- `pre_tool_call` hook 和 callback 有什么区别？为什么安全策略应该放在 hook 而不是 UI callback？
- `_persist_session()` 为什么要在失败、中断、partial 路径也调用？
- 上下文压缩为什么要有 preflight，而不是等 API 报错？
- streaming 在 Hermes 里除了展示，还有什么稳定性价值？
- `interrupt()` 和 `steer()` 分别解决什么人机协作问题？

这一节的核心迁移结论：

```text
业务 Agent 的主能力不是“会调用 LLM”，
而是“能在受控边界内让 LLM 反复决策、调用工具、吸收结果，
同时处理模型、工具、网络、上下文、用户中断和持久化的真实生产问题”。
```


## 3. Memory 记忆系统

待分析。

## 4. 多智能体 / 子 Agent

待分析。

## 5. Tool System 工具系统

待分析。

## 6. Hook / 生命周期

待分析。

## 7. 安全策略

待分析。

## 8. Cron / Scheduler

待分析。

## 9. 工程目录设计

待分析。

## 10. 可迁移模块清单

待分析。

## 11. 我的 Agent 项目模板

待分析。

## 12. 架构图

### 项目整体架构草图

```mermaid
flowchart TD
    User[用户输入] --> Entry[入口层<br/>CLI / TUI / Gateway / API / ACP]
    Entry --> Agent[AIAgent<br/>run_conversation]
    Agent --> Prompt[System Prompt<br/>History / Memory / Context]
    Prompt --> LLM[LLM Provider<br/>OpenAI / Anthropic / Bedrock / Others]
    LLM --> Decision{模型输出}
    Decision -->|文本| Response[最终响应]
    Decision -->|tool_calls| ToolDispatch[model_tools.handle_function_call]
    ToolDispatch --> Registry[ToolRegistry.dispatch]
    Registry --> Tools[tools/*.py]
    Tools --> ToolResult[tool result]
    ToolResult --> Agent
    Agent --> SessionDB[SessionDB<br/>会话 / 消息 / 搜索 / 成本]
    Agent --> Memory[MemoryManager<br/>providers / plugins]
    Response --> Entry
```

## 13. 学习计划

待分析。

## 14. 优先掌握的 10 个能力点

待分析。

## 15. 对话阶段记录

### 2026-05-30

- 已确认 `D:\Python_Project\Hermers\学习文档` 作为主要学习文件夹。
- 已确认采用一个主 Markdown 文件记录后续学习内容，文件名为 `Hermes源码学习笔记.md`。
- 保留现有 `GPT给的学习目录.md` 不动，作为原始提问稿和需求存档。
- 已完成第 1 步：使用 CodeGraph 建立项目整体认知。
- 下一步待分析：Agent 主链路、Memory、Tool System、Hook / 生命周期、安全策略、多智能体、Cron / Scheduler、工程目录设计、可迁移模块。
