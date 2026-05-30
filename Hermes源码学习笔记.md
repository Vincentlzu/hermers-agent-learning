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

`run_agent.py` 不适合从第 1 行顺序读。它是一个大型 Agent Runtime 文件，应该按主题学习：

| 顺序 | 学习主题 | 重点方法 | 学习目的 |
|---|---|---|---|
| 1 | 生命周期总览 | `AIAgent.__init__()`、`run_conversation()`、`chat()` | 先知道 Agent 从创建到返回结果经历什么 |
| 2 | 状态装配 | `__init__()`、`reset_session_state()`、`switch_model()` | 看模型、工具、回调、session、memory、fallback 如何装配 |
| 3 | Prompt 与上下文 | `_build_system_prompt()`、`_format_tools_for_system_message()`、`_compress_context()` | 学如何把 persona、工具、memory、skills、上下文压缩组合进 Agent |
| 4 | LLM 请求层 | `_get_transport()`、`_build_api_kwargs()`、`_interruptible_api_call()`、`_interruptible_streaming_api_call()` | 学多模型、多协议、流式响应、超时和中断 |
| 5 | 模型输出处理 | `_build_assistant_message()`、`_extract_reasoning()`、`_should_treat_stop_as_truncated()` | 学如何处理 reasoning、截断、空响应、异常响应 |
| 6 | 工具执行闭环 | `_execute_tool_calls()`、`_invoke_tool()`、`_execute_tool_calls_sequential()`、`_execute_tool_calls_concurrent()` | 学 function calling 如何变成真实工具执行 |
| 7 | 会话与记忆 | `_persist_session()`、`_flush_messages_to_session_db()`、`_sync_external_memory_for_turn()` | 学对话持久化、记忆同步、长期上下文 |
| 8 | 可靠性工程 | `_try_activate_fallback()`、`_recover_with_credential_pool()`、`_cleanup_dead_connections()`、`_try_recover_primary_transport()` | 学 retry、fallback、凭证刷新、连接恢复 |
| 9 | 人机协作控制 | `interrupt()`、`clear_interrupt()`、`steer()`、`_drain_pending_steer()` | 学运行中打断、追加指令、用户接管 |
| 10 | 可观测与收尾 | `_emit_status()`、`_touch_activity()`、`_save_session_log()`、`close()` | 学日志、状态、活动心跳、资源释放 |

最值得借鉴的特殊处理：

- `iteration_budget`：防止 Agent 和子 Agent 无限循环。
- `effective_task_id`：隔离工具执行环境，尤其是终端、浏览器、子 Agent。
- system prompt 缓存：保持 prompt prefix 稳定，提高缓存命中率。
- memory/plugin context 注入 user message：不污染 system prompt，同时保留临时上下文。
- preflight context compression：请求前主动压缩，避免直接被模型 API 拒绝。
- tool call repair：修复错误工具名、坏 JSON、孤立 tool result。
- sequential / concurrent tool execution：安全时并发，复杂或有副作用时顺序执行。
- checkpoint before mutation：写文件、patch、危险 terminal 前先保存快照。
- interrupt-aware backoff：retry 等待期间也能响应用户中断。
- fallback chain：provider 失败时切换备用模型，而不是原地死等。
- credential refresh：401 时尝试刷新 Codex / Nous / Copilot / Anthropic 凭证。
- session persistence：每轮保存 messages、usage、cost，方便追踪和恢复。

迁移到自己的项目时，不建议照搬这个大文件结构。更适合拆成：

```text
agent_runner.py        # 主生命周期
llm_client.py          # 模型调用与 provider 适配
tool_executor.py       # 工具校验、执行、结果包装
context_manager.py     # prompt、memory、压缩
session_store.py       # 会话持久化
recovery_policy.py     # retry、fallback、错误分类
lifecycle_hooks.py     # hook / callback
safety_policy.py       # 权限、审批、危险操作拦截
```

### 第一课：`AIAgent.__init__()` 学习重点

`AIAgent.__init__()` 的本质是“装配一个可运行的 Agent Runtime”。它做的不是简单保存参数，而是把 Agent 运行所需的模型、工具、上下文、记忆、会话、容错和可观测能力全部组装起来。

可以把初始化分成 10 个装配区：

| 区域 | 源码范围 | 做什么 | 值得学习的点 |
|---|---|---|---|
| 基础运行参数 | `833-980` | 保存 model、provider、platform、user/chat/thread、toolsets、callbacks 等 | Agent 初始化不只需要模型，还需要身份、入口、工具边界、回调 |
| API mode 自动识别 | `975-1058` | 根据 provider/base_url/model 判断走 chat completions、Codex Responses、Anthropic Messages、Bedrock Converse | 多模型项目不要把协议写死，应该有协议路由层 |
| 回调和中断状态 | `1068-1116` | 保存工具、思考流、状态、step callback，并初始化 interrupt、steer、子 Agent 状态 | 生产 Agent 必须支持运行中打断、追加指导、跨平台状态通知 |
| 请求策略 | `1118-1183` | provider routing、工具过滤、max_tokens、reasoning、prompt caching、iteration budget、activity tracking | Agent 是长任务系统，需要预算、心跳、缓存、请求策略 |
| 日志与流式状态 | `1184-1230` | 初始化日志、quiet mode、stream callback、session message override、图片 fallback cache | CLI/Gateway/TUI 不同入口需要不同输出策略 |
| LLM client 构建 | `1231-1442` | 根据 api_mode 创建 Anthropic、Bedrock 或 OpenAI-compatible client | provider 接入要集中处理认证、headers、timeout、base_url |
| fallback chain | `1444-1467` | 保存备用 provider/model 列表 | 业务 Agent 不能只依赖一个模型供应商 |
| 工具面装配 | `1469-1498` | 读取工具定义，形成 `self.tools` 和 `self.valid_tool_names` | 工具 schema 和可用工具名要在初始化时明确 |
| 会话与本地状态 | `1518-1581` | 生成 session_id、session log、SessionDB、TodoStore、checkpoint manager | 每个 Agent run 都要可追踪、可恢复 |
| Memory / Context / Compression | `1583-1956` | 读取 memory config，初始化 MemoryManager，注入 memory tools，选择 context engine，初始化 compressor | 长上下文和长期记忆是 Agent 工程的核心基础设施 |
| 成本与 runtime 快照 | `1958-2046` | token/cost 计数、Ollama context、compression feasibility、primary runtime snapshot | 为 usage 统计、模型切换、fallback 后恢复做准备 |

#### 初始化阶段的关键设计

1. `AIAgent` 是有身份的。

它记录 `platform`、`user_id`、`chat_id`、`thread_id`、`gateway_session_key`。这说明 Hermes 的 Agent 不是只服务本地 CLI，而是能嵌入 Telegram、Discord、Slack、API Server 等多入口系统。

业务迁移时也应该这样设计：客服 Agent 至少需要 `tenant_id`、`user_id`、`conversation_id`、`channel`，否则后期很难做权限、记忆隔离和审计。

2. `api_mode` 是自动推断的。

Hermes 支持多种模型协议：

- `chat_completions`
- `codex_responses`
- `anthropic_messages`
- `bedrock_converse`

它会根据 provider、base_url、model 自动判断，而不是在主循环里到处写 if-else。这个思路值得迁移：业务项目最好有 `LLMTransport` / `ModelAdapter` 抽象。

3. 回调是跨入口适配层。

`tool_progress_callback`、`tool_start_callback`、`tool_complete_callback`、`thinking_callback`、`step_callback`、`stream_delta_callback`、`status_callback` 这些参数，让同一个 Agent Runtime 可以服务 CLI、TUI、Gateway、API。

这对业务项目很重要：Agent 核心不应该直接依赖 WebSocket、HTTP Response、飞书消息或终端输出，而应该通过 callback / event 适配出去。

#### `run_agent.py` 里的属性分组

`AIAgent` 的属性很多，不建议逐个死记。更好的方式是按“Agent 运行时需要哪些能力”来分组看：

| 属性类别 | 代表属性 | 负责什么 | 业务项目迁移理解 |
|---|---|---|---|
| 模型与协议 | `model`、`provider`、`base_url`、`api_mode`、`client`、`_transport_cache` | 决定调用哪个模型、走哪种 API 协议 | 相当于后端里的第三方服务客户端和协议适配层 |
| 任务与循环控制 | `max_iterations`、`iteration_budget`、`tool_delay`、`_api_call_count`、`_current_task_id` | 控制一次任务最多跑多少轮、工具调用节奏和当前任务 ID | 防止 Agent 无限循环，方便做任务追踪 |
| 用户与会话身份 | `session_id`、`platform`、`_user_id`、`_chat_id`、`_thread_id`、`_gateway_session_key` | 标识这次 Agent 运行属于哪个用户、会话、渠道 | 客服、企业内部 Agent 必须做身份隔离和审计 |
| 工具系统 | `tools`、`valid_tool_names`、`enabled_toolsets`、`disabled_toolsets`、`_current_tool`、`_executing_tools` | 保存模型可见工具 schema、工具白名单、工具执行状态 | 工具层要可注册、可限制、可观测 |
| 记忆与上下文 | `_memory_store`、`_memory_manager`、`_memory_enabled`、`context_compressor`、`compression_enabled` | 管理长期记忆、用户画像、上下文压缩 | 业务 Agent 不只是一次请求响应，还要有上下文连续性 |
| 输出与事件回调 | `tool_progress_callback`、`status_callback`、`stream_delta_callback`、`thinking_callback`、`reasoning_callback` | 把 Agent 内部事件通知给 CLI、TUI、Gateway、API | Agent 核心不绑定具体 UI，外部入口自己决定怎么展示 |
| 可靠性与 fallback | `_fallback_chain`、`_fallback_index`、`_fallback_activated`、`_credential_pool` | 模型失败、额度问题、供应商异常时切备用模型或凭证 | 生产系统需要降级和恢复，不应只依赖一个模型 |
| 中断与人工介入 | `_interrupt_requested`、`_interrupt_message`、`_pending_steer`、`_active_children` | 支持用户中断、追加指令、子 Agent 管理 | 长任务 Agent 必须能停、能改方向、能管并发子任务 |
| 日志与成本统计 | `session_log_file`、`session_tokens_*`、`total_*_cost`、`_session_messages` | 记录会话轨迹、token、成本和调试日志 | 用于审计、复盘、计费、问题定位 |

一句话理解：`AIAgent` 不是一个“调用 LLM 的函数”，而是一个“Agent Runtime”。它同时管理模型、工具、记忆、状态、事件、日志、容错和会话。

#### 什么是 callback 回调

回调可以这样理解：

> 你把一个函数交给 Agent。Agent 运行到某个时刻时，回过头调用你给它的这个函数。

最小例子：

```python
def on_status(kind, text):
    print(f"[{kind}] {text}")

agent = AIAgent(
    model="xxx",
    status_callback=on_status,
)

# Agent 内部某处会调用：
# self.status_callback("lifecycle", "正在调用模型")
```

这和普通函数调用的区别是：不是你主动每一步都去问 Agent 状态，而是 Agent 在关键事件发生时主动通知你。

为什么 Hermes 大量使用 callback？因为 `run_agent.py` 是核心运行时，它不应该知道外面是命令行、网页、TUI、Telegram 还是 API Server。它只负责发出事件，外层决定怎么展示。

| 回调属性 | 触发时机 | 回调大概收到什么 | 用来做什么 |
|---|---|---|---|
| `status_callback` | 生命周期状态或警告发生时 | `kind`, `text`，例如 `"lifecycle"`、`"warn"` | 给前端/终端显示“正在重试”“记忆写入失败但任务继续”等状态 |
| `stream_delta_callback` | 模型流式输出可见文本时 | 一小段文本 delta | 像 ChatGPT 一样边生成边显示 |
| `thinking_callback` | 模型还在思考、等待或准备时 | 状态文本 | 让 UI 显示“正在思考/正在处理”，避免用户以为卡死 |
| `reasoning_callback` | 模型输出 reasoning delta 时 | reasoning 文本片段 | 给支持 reasoning 展示的界面单独显示思考内容 |
| `tool_gen_callback` | 模型开始生成某个工具调用参数时 | `tool_name` | 工具参数很长时，提前显示“正在准备调用 write_file” |
| `tool_progress_callback` | 工具开始、完成、子 Agent 工具进度等 | `event_type`, `name`, `preview`, `args`, `duration`, `is_error` | 粗粒度工具进度，适合前端事件流和任务进度条 |
| `tool_start_callback` | 某个 tool call 真正开始执行时 | `tool_call_id`, `name`, `args` | 精确记录工具调用开始，适合审计和 UI 展开详情 |
| `tool_complete_callback` | 某个 tool call 执行完成时 | `tool_call_id`, `name`, `args`, `result` | 精确记录工具结果，适合审计、diff 展示、日志 |
| `interim_assistant_callback` | 中间轮次出现可展示的 assistant 文本时 | `content`, `already_streamed` | 多轮工具调用中，先展示阶段性说明 |
| `clarify_callback` | Agent 需要向用户澄清时 | `question`, `choices` | 工具或 Agent 信息不足时，阻塞等待用户选择/输入 |
| `step_callback` | Agent 主循环每一轮开始附近 | 当前轮次、上一轮工具 | 展示“第几轮执行”、做调试或自动化观察 |

#### 三个你提到的回调

| 回调 | 白话解释 | 在业务里的典型用途 |
|---|---|---|
| `tool_progress_callback` | “工具进度广播”。工具开始、完成、子 Agent 工具事件，都可以通过它告诉外层 | 客服 Agent 显示“正在查询订单”；数据分析 Agent 显示“正在执行 SQL”；运营 Agent 显示“正在生成活动名单” |
| `status_callback` | “Agent 状态广播”。用于生命周期消息和警告 | 显示“模型失败，切换备用模型”“记忆同步失败但不影响本次回答” |
| `stream_delta_callback` | “答案流式输出”。模型每生成一小段可见文本，就通知外层 | Web 前端/SSE/WebSocket/CLI 实现打字机效果 |

#### 回调在 Hermes 里的接线方式

```text
外层入口
  CLI / TUI / Gateway / API
      |
      | 创建 AIAgent 时传入 callback 函数
      v
AIAgent.__init__()
  self.status_callback = status_callback
  self.stream_delta_callback = stream_delta_callback
  self.tool_progress_callback = tool_progress_callback
      |
      | Agent 运行中触发事件
      v
run_conversation / _execute_tool_calls / streaming API
      |
      | 调用 self.xxx_callback(...)
      v
外层入口收到事件
  CLI 打印
  TUI 发 WebSocket/SSE 事件
  API Server 推送 JSON event
```

关键源码位置：

| 源码 | 作用 |
|---|---|
| `hermes-agent/run_agent.py:861-871` | `AIAgent.__init__()` 接收 callback 参数 |
| `hermes-agent/run_agent.py:1068-1079` | 把 callback 保存到 `self.xxx_callback` |
| `hermes-agent/run_agent.py:2358-2378` | `_emit_status()` / `_emit_warning()` 触发 `status_callback` |
| `hermes-agent/run_agent.py:5941-5959` | `_fire_stream_delta()` 触发 `stream_delta_callback` |
| `hermes-agent/run_agent.py:5970-5983` | `_fire_tool_gen_started()` 触发 `tool_gen_callback` |
| `hermes-agent/run_agent.py:8414-8425` | 并发工具开始时触发 `tool_progress_callback` 和 `tool_start_callback` |
| `hermes-agent/run_agent.py:8571-8603` | 并发工具完成时触发 `tool_progress_callback` 和 `tool_complete_callback` |
| `hermes-agent/cli.py:3370-3390` | CLI 创建 Agent 时把 callback 接到终端显示函数 |
| `hermes-agent/tui_gateway/server.py:1147-1166` | TUI/Gateway 把 callback 转成前端事件 |

#### 为什么这个设计值得学

普通后端服务经常是：

```text
收到请求 -> 查数据库/调服务 -> 返回结果
```

但 Agent 任务经常是：

```text
收到任务 -> 模型思考 -> 生成工具参数 -> 调工具 -> 工具耗时很久 -> 失败重试 -> 再问模型 -> 再调工具 -> 最终回答
```

这中间如果没有 callback / event 机制，用户只能看到“请求一直没返回”。生产体验会很差，也很难审计 Agent 到底干了什么。

所以 Hermes 的设计价值是：把 Agent 核心运行和 UI/平台展示解耦。核心只发事件，外层自己决定打印、推送、记录、审计、展示进度条还是写日志。

迁移到自己的业务项目时，可以先实现一个最小事件接口：

```python
class AgentCallbacks:
    def on_status(self, kind: str, text: str): ...
    def on_stream_delta(self, text: str): ...
    def on_tool_start(self, tool_call_id: str, name: str, args: dict): ...
    def on_tool_complete(self, tool_call_id: str, name: str, result: str): ...
```

早期可以只是打印日志；等接 Web 前端时，把它换成 WebSocket/SSE 推送；等做企业审计时，把同样的事件写入数据库。

#### callback 和 hook 是不是一个东西

它们很像，但在工程语义上不完全一样。

| 概念 | 白话解释 | 谁注册 | 谁触发 | 主要用途 | 是否通常改变主流程 |
|---|---|---|---|---|---|
| callback | “我把函数交给你，事情发生时你通知我” | 创建 `AIAgent` 的外层入口，例如 CLI/TUI/API | `AIAgent` 运行过程中直接调用 `self.xxx_callback(...)` | 显示进度、流式输出、询问用户、审计记录 | 通常不改变，偏通知 |
| hook | “系统在固定生命周期点开放一个插槽，插件可以插进来做事” | 插件系统 / 业务扩展模块 | `invoke_hook("hook_name", ...)` 统一触发 | 注入上下文、拦截工具、初始化会话、审计、安全策略 | 可以改变或拦截，比如 block 工具调用 |
| lifecycle event | “生命周期阶段发生了某个事件” | 系统定义 | callback 或 hook 都可以承载 | 表达 Agent 正在进入哪个阶段 | 本身只是事件名 |

所以关系是：

```text
生命周期阶段
  ├─ 可以触发 callback：通知 UI / 平台 / 用户
  └─ 可以触发 hook：给插件 / 业务策略 / 安全模块扩展
```

可以用做饭类比：

- 生命周期：备菜、下锅、翻炒、出锅。
- callback：厨师每到一步告诉你“正在下锅”“快好了”。
- hook：厨房规则允许在“下锅前”检查食材是否过期，在“出锅后”自动拍照留档。

对应到 Agent：

- 生命周期：开始会话、构建上下文、调用 LLM、解析模型输出、调用工具、处理工具结果、继续循环、结束任务。
- callback：把“正在调用工具”“模型输出了一段文本”“任务状态变化”告诉外部界面。
- hook：在“调用 LLM 前”注入记忆，在“调用工具前”做安全检查，在“API 请求后”记录审计数据。

#### Hermes 里 callback 和 hook 的实际分工

Hermes 不是只有 callback，它也有明确的插件 Hook 系统。

| 生命周期点 | Hermes 实现 | 类型 | 作用 |
|---|---|---|---|
| 新 session 创建 | `invoke_hook("on_session_start", ...)` | plugin hook | 插件初始化 session 级状态，例如预热 memory |
| LLM 调用前 | `invoke_hook("pre_llm_call", ...)` | plugin hook | 插件返回上下文，注入当前 user message |
| API 请求前 | `invoke_hook("pre_api_request", ...)` | plugin hook | 记录请求元数据、审计、指标 |
| API 请求后 | `invoke_hook("post_api_request", ...)` | plugin hook | 记录耗时、usage、finish_reason、工具调用数量 |
| 工具调用前 | `get_pre_tool_call_block_message()` -> `pre_tool_call` | plugin hook | 安全策略、权限控制、审批拦截，可返回 block |
| 每轮 Agent 循环 | `step_callback(api_call_count, prev_tools)` | callback | 给 Gateway/UI 发 agent step 事件 |
| 状态变化 | `status_callback("lifecycle"/"warn", text)` | callback | 给用户展示状态或警告 |
| 流式文本 | `stream_delta_callback(text)` | callback | 前端/终端逐段显示模型回答 |
| 工具开始/结束 | `tool_progress_callback`、`tool_start_callback`、`tool_complete_callback` | callback | 展示工具进度，记录工具调用明细 |

关键区别：

- `status_callback`、`stream_delta_callback`、`tool_progress_callback` 是 `AIAgent` 构造参数，偏“外部入口接收事件”。
- `pre_llm_call`、`pre_api_request`、`post_api_request`、`pre_tool_call` 是插件 Hook，偏“在生命周期点扩展或干预系统”。
- `pre_tool_call` 比普通 callback 更强，因为它可以返回 `{"action": "block", "message": "..."}` 来阻止工具执行。

源码位置：

| 源码 | 作用 |
|---|---|
| `hermes-agent/hermes_cli/plugins.py:954` | `PluginManager.invoke_hook()`：统一触发插件 Hook |
| `hermes-agent/hermes_cli/plugins.py:1062` | 模块级 `invoke_hook()` 入口 |
| `hermes-agent/hermes_cli/plugins.py:1071` | `get_pre_tool_call_block_message()`：检查 `pre_tool_call` 是否要阻止工具 |
| `hermes-agent/run_agent.py:9385` | 新 session 时触发 `on_session_start` |
| `hermes-agent/run_agent.py:9477` | LLM 调用前触发 `pre_llm_call` |
| `hermes-agent/run_agent.py:9924` | API 请求前触发 `pre_api_request` |
| `hermes-agent/run_agent.py:11615` | API 请求后触发 `post_api_request` |
| `hermes-agent/run_agent.py:8238` | `_invoke_tool()` 里工具执行前检查 `pre_tool_call` |

#### 用业务项目怎么理解

如果你做客服 Agent：

- `stream_delta_callback`：把模型回答实时推给前端聊天窗口。
- `tool_progress_callback`：告诉用户“正在查询订单”“正在查询物流”。
- `status_callback`：告诉用户“系统繁忙，正在重试”。
- `pre_llm_call hook`：把用户历史订单、会员等级、最近投诉记录注入上下文。
- `pre_tool_call hook`：检查 Agent 是否有权限退款；没有权限就 block。
- `post_api_request hook`：记录本次模型调用耗时和 token 成本。

这时候 callback 和 hook 的区别就很清楚：

```text
callback：让外部知道 Agent 正在干什么。
hook：让外部有机会参与、增强或拦截 Agent 正在干什么。
```

### 第二课：`run_conversation()` 主循环

`run_conversation()` 是 Hermes Agent 真正“活起来”的地方。`__init__()` 负责把模型、工具、记忆、回调、fallback 等零件装好；`run_conversation()` 负责把这些零件按一次用户任务串起来运行。

#### 函数签名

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

#### 主循环的核心结构

最核心的结构可以抽象成：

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

Hermes 的代码很长，是因为它把生产系统里会遇到的各种脏情况都包进去了：模型返回空、工具名幻觉、JSON 参数坏掉、上下文太长、流断开、429 限流、401 凭证过期、provider 返回 malformed response、用户中断、fallback 切换、记忆同步等。

#### 生产脏情况处理表

这张表是 `run_conversation()` 里真正值得反复看的实践财富。Demo 级 Agent 通常只实现“模型返回工具调用 -> 执行工具 -> 再问模型”，但生产级 Agent 的难点在于下面这些不稳定因素。

| 脏情况 | 现实表现 | Hermes 的处理方式 | 关键源码区域 | 业务项目迁移建议 |
|---|---|---|---|---|
| 用户输入含非法字符 | 从 Word、网页、IM 复制内容时带有 surrogate，JSON 序列化或 SDK 请求崩溃 | `_sanitize_surrogates()` 清理 `user_message` 和 `persist_user_message` | `run_agent.py:9220-9255` | 所有用户输入入 Agent 前先做编码清洗，尤其是企业 IM 和富文本来源 |
| 历史里泄漏 memory context | 上一轮注入的 `<memory-context>` 被保存，下一轮又作为用户文本出现 | `sanitize_context()` 从用户输入和持久化文本里剥离泄漏上下文 | `run_agent.py:9235-9255` | 临时上下文和真实用户文本必须隔离，入库前清理内部标签 |
| 上一轮 fallback 污染下一轮 | 某次失败切到备用模型后，下一轮还留在备用模型 | 开始时 `_restore_primary_runtime()` 恢复 primary runtime | `run_agent.py:9218-9230` | fallback 应该是“本轮恢复策略”，下一轮默认回主模型，除非配置明确变更 |
| 死 TCP 连接 | provider 断流或网络异常后，下次请求卡在旧连接上 | `_cleanup_dead_connections()` 预清理僵尸连接，并用 `status_callback` 提示 | `run_agent.py:9275-9290` | 长连接客户端要有健康检查，不要盲目信任 SDK 连接池 |
| 会话历史过长 | 还没调用模型就可能超过上下文窗口 | 进入主循环前估算 token，提前 `_compress_context()` | `run_agent.py:9418-9470` | 不要等 API 报 413/400 才压缩，长会话进入模型前先做 preflight |
| 插件上下文污染 system prompt | Memory / plugin 动态内容改变 system prompt，破坏 prompt cache | `pre_llm_call` 的上下文只注入当前 user message，不改 system prompt | `run_agent.py:9477-9511` | system prompt 保持稳定，动态业务上下文放 user/context block |
| 用户运行中打断 | 用户发送 `/stop` 或新消息，Agent 还在 API/backoff/tool 执行 | 主循环、retry sleep、工具并发等待都检查 `_interrupt_requested` | `run_agent.py:9520-9560`、`10060-11550` | 长任务必须可中断，sleep/backoff 也要分片检查中断 |
| Agent 无限循环 | 模型反复调用工具或无法完成 | `max_iterations` + `IterationBudget` 控制总轮次，耗尽后请求模型总结 | `run_agent.py:9520-9600`、`12440-12480` | 所有 Agent 主循环都要有硬预算，不能只靠模型自觉停止 |
| 工具调用参数损坏 | 历史里的 tool_call arguments 被截断或不是合法 JSON | 请求前 `_sanitize_tool_call_arguments()`，工具前 JSON 校验和修复 | `run_agent.py:9640-9660`、`11720-12020` | 工具参数必须走结构化校验，坏参数不能直接执行 |
| API 消息格式被污染 | 历史中有 provider 私有字段、orphan tool result、未知字段 | 构建 `api_messages` 时移除内部字段、修复 tool/result 配对 | `run_agent.py:9640-9820` | 内部消息模型和发给 LLM 的 API 消息模型要分离 |
| 严格 provider 拒绝未知字段 | Mistral、Fireworks 等对多余字段敏感 | `_sanitize_tool_calls_for_strict_api()`、移除 `finish_reason`、内部 marker | `run_agent.py:9660-9750` | 不同 provider 要有 adapter/sanitizer，不要一套消息结构硬发所有模型 |
| API 返回 malformed response | response 为空、没有 choices、content 结构异常 | validate response，失败后 retry，优先尝试 fallback | `run_agent.py:10060-10220` | LLM 响应必须校验结构，不能假设 SDK 返回一定合法 |
| 模型输出被截断 | `finish_reason=length`，文本或 tool call 参数只生成一半 | 文本截断时请求 continuation；工具参数截断时拒绝执行 | `run_agent.py:10220-10580` | 截断的工具调用绝不能执行，宁愿重试或返回 partial |
| reasoning 用完输出预算 | 模型把 token 都花在 thinking 上，没有可见回答 | 检测 thinking exhausted，给用户明确修复建议 | `run_agent.py:10280-10340` | reasoning 模型要监控“有思考无答案”，必要时降 reasoning effort |
| 429 限流或余额问题 | provider rate limit、billing/quota 错误 | 错误分类、credential pool、Nous rate guard、fallback、Retry-After backoff | `run_agent.py:10900-11550` | 区分限流、余额、上游容量，不要无脑重试烧额度 |
| 401 凭证过期 | Codex / Anthropic / Nous / Copilot token 失效 | 针对不同 provider 尝试刷新凭证，失败给出诊断 | `run_agent.py:10620-10880` | provider auth 恢复要分类型处理，错误信息要能指导运营排障 |
| 413 或 context overflow | 请求体太大、上下文超窗、max_tokens 设置过大 | 错误分类后压缩上下文、降低 context tier 或临时降低 max output tokens | `run_agent.py:11100-11350` | 上下文错误不等于“模型坏了”，要区分输入太长和输出 cap 太大 |
| 非重试型客户端错误 | 参数错误、权限错误、4xx 明确失败 | 先尝试 fallback，仍失败则停止并避免污染超大失败会话 | `run_agent.py:11350-11430` | 不可恢复错误要尽快失败，避免把失败输入继续写大历史 |
| 流式连接中断 | SSE 连接掉线、代理断流、大工具调用生成中断 | 优先 streaming 做健康检查；已流式给用户的内容可作为 partial recovery | `run_agent.py:9950-10020`、`12080-12120` | 流式输出要记录已交付内容，断流时可以恢复可见结果 |
| 模型幻觉工具名 | 模型调用不存在的工具 | 尝试 `_repair_tool_call()`，仍无效则把可用工具列表作为 tool error 反馈给模型 | `run_agent.py:11720-11780` | 工具注册表必须提供白名单和纠错提示，模型不能越权造工具 |
| 工具 JSON 参数坏掉 | 工具参数不是合法 JSON，或空字符串、类型错误 | 空参数转 `{}`，坏 JSON 最多重试；失败后注入工具错误让模型自修 | `run_agent.py:11780-11950` | 工具参数校验失败时优先让模型自修，而不是直接崩掉会话 |
| 重复或过量子 Agent 调用 | 模型重复 delegate，或一次派发过多子任务 | `_cap_delegate_task_calls()`、`_deduplicate_tool_calls()` | `run_agent.py:11950-12020` | 多 Agent 派发要有限流、去重和最大并发策略 |
| 工具后模型空响应 | 工具执行完后模型没有继续总结或下一步 | 追加 nudge user message，让模型处理工具结果继续 | `run_agent.py:12150-12210` | 工具结果之后要有“模型沉默恢复”机制 |
| housekeeping 工具后的空响应 | 模型已经回答，同时顺手写 memory/todo，下一轮空了 | 使用上一轮 content 作为最终回答 | `run_agent.py:12120-12150` | 区分“业务工具”和“收尾工具”，不要为了 memory 写入多跑一轮 |
| reasoning-only 响应 | 只有 reasoning 字段，没有可见文本 | append thinking prefill，继续一轮让模型产出文本 | `run_agent.py:12210-12260` | reasoning 模型要把“思考”和“可见回答”分开处理 |
| 多次空响应 | 模型连续没有可见输出 | 最多重试，之后尝试 fallback，仍失败返回 `(empty)` 并记录原因 | `run_agent.py:12260-12350` | 空响应是常见模型退化信号，应有重试和 fallback |
| 中途结束但最后一条是 tool | 用户感觉 Agent “突然停了” | 结束时记录 `_turn_exit_reason`，如果最后是 tool result 打 warning | `run_agent.py:12480-12560` | Agent 每次退出都要记录原因，方便排查“卡住/停住” |
| 记忆同步失败 | 外部 memory provider 写入或 prefetch 失败 | 多数 memory 操作 fail-open，不阻断主任务 | `run_agent.py:9520-9550`、`12620-12660` | 记忆系统是增强能力，不应轻易拖垮主业务链路 |
| 插件 Hook 失败 | 插件异常可能破坏主循环 | 每个 `invoke_hook` 外层 try/except，记录 warning 后继续 | 多处 hook 调用 | 插件扩展点必须隔离异常，不能让插件炸掉核心 Agent |

这张表可以作为你以后设计业务 Agent 的“生产脏情况 checklist”。早期业务项目不需要全部实现，但至少要优先覆盖：工具白名单、JSON 参数校验、最大轮次、中断、上下文压缩、API retry/fallback、工具前安全拦截、退出原因日志。

#### 输入输出边界防御补充

`run_conversation()` 一开始做的 `_install_safe_stdio()`、`_sanitize_surrogates()`、`sanitize_context()`，本质上都是“边界防御”：在 Agent 真正开始调用模型和工具前，先把容易炸主流程的输入输出问题处理掉。

| 防御点 | 源码 | 解决的问题 | 怎么处理 |
|---|---|---|---|
| 安全 stdio | `run_agent.py::_install_safe_stdio()`、`_SafeWriter` | `print()` / `stderr.write()` 在 daemon、Docker、systemd、断开的管道中抛 `OSError` 或 `ValueError`，导致 Agent 崩溃 | 用 `_SafeWriter` 包一层 `sys.stdout` / `sys.stderr`，`write()` 和 `flush()` 捕获异常，输出失败不影响 Agent 主流程 |
| surrogate 清理 | `run_agent.py::_sanitize_surrogates()` | 用户复制的富文本或模型 reasoning 中可能出现 UTF-8 不合法的 surrogate code point，导致 `json.dumps()` 或 SDK 请求失败 | 用正则 `[\ud800-\udfff]` 找到 surrogate，替换成 `\ufffd` replacement character |
| messages surrogate 清理 | `run_agent.py::_sanitize_messages_surrogates()` | surrogate 不只在用户正文，也可能藏在 tool call arguments、reasoning、metadata 等嵌套字段 | 遍历 messages、content、tool_calls、function.arguments、额外嵌套字段，原地替换 |
| memory context 清理 | `agent/memory_manager.py::sanitize_context()` | 临时注入的 `<memory-context>` 或系统说明被保存进历史，下一轮又作为用户输入污染模型 | 用正则删除完整 memory-context block、system note、残留 fence tag |

##### 什么是安全 stdio

`stdio` 指标准输入输出流，主要是：

- `sys.stdout`：普通输出，例如 `print()`
- `sys.stderr`：错误输出，例如异常日志

“安全 stdio”不是 Python 标准库里的概念，而是 Hermes 自己做的一层保护。源码里 `_install_safe_stdio()` 会把 `sys.stdout` 和 `sys.stderr` 替换成 `_SafeWriter`：

```python
def _install_safe_stdio() -> None:
    for stream_name in ("stdout", "stderr"):
        stream = getattr(sys, stream_name, None)
        if stream is not None and not isinstance(stream, _SafeWriter):
            setattr(sys, stream_name, _SafeWriter(stream))
```

`_SafeWriter.write()` 的核心逻辑：

```python
def write(self, data):
    try:
        return self._inner.write(data)
    except (OSError, ValueError):
        return len(data) if isinstance(data, str) else 0
```

也就是说：正常时和原来的 stdout/stderr 一样；如果输出管道坏了，就吞掉异常，不让 Agent 因为“打印失败”而崩溃。

这在 Agent 项目里很重要，因为 Agent 的主流程可能在 exception handler、并发子 Agent、后台任务、systemd 服务里打印日志。如果这时候 stdout 已关闭，普通 `print()` 也可能变成致命错误。

##### 什么是 surrogate 清理

surrogate 是 Unicode 里的特殊码位范围：`\ud800-\udfff`。它们本来用于 UTF-16 内部编码，单独出现时不是合法 UTF-8 文本。

现实来源包括：

- 从 Word / Google Docs / 网页复制粘贴
- 某些 IM 富文本
- 某些模型或 provider 返回异常 reasoning 字段
- 历史消息中保存了坏字符

Hermes 的处理很直接：

```python
_SURROGATE_RE = re.compile(r'[\ud800-\udfff]')

def _sanitize_surrogates(text: str) -> str:
    if _SURROGATE_RE.search(text):
        return _SURROGATE_RE.sub('\ufffd', text)
    return text
```

`\ufffd` 是 replacement character，显示出来通常是 `�`。这表示“这里原来有个非法字符，我把它替换掉了”。这样比直接删除更可追踪，也能避免 JSON / SDK 崩溃。

##### 什么是泄漏的 memory context

Hermes 会把外部记忆临时包成这样的块注入给模型：

```text
<memory-context>
[System note: The following is recalled memory context, NOT new user input...]

...
</memory-context>
```

这个 block 的设计是为了告诉模型：“这是召回的背景记忆，不是用户刚刚说的话。”

问题是：如果某些 memory provider、历史保存、网关续聊逻辑把这段临时上下文保存进了会话历史，下一轮它可能重新出现在 `user_message` 里。模型就可能把旧记忆当成用户新输入，造成上下文污染。

所以 `run_conversation()` 开始时会调用：

```python
user_message = sanitize_context(user_message)
persist_user_message = sanitize_context(persist_user_message)
```

`sanitize_context()` 在 `agent/memory_manager.py`：

```python
def sanitize_context(text: str) -> str:
    text = _INTERNAL_CONTEXT_RE.sub('', text)
    text = _INTERNAL_NOTE_RE.sub('', text)
    text = _FENCE_TAG_RE.sub('', text)
    return text
```

它会清理三类东西：

- 完整的 `<memory-context>...</memory-context>` block
- 内部 system note
- 残留的 `<memory-context>` / `</memory-context>` 标签

业务迁移时，这个思路非常重要：所有“临时注入给模型看的上下文”都应该有明确边界，而且在入库、恢复历史、再次进入 Agent 前要能被清理掉。

#### 每个阶段的重点

| 阶段 | 源码位置 | 做什么 | 值得学习的设计 |
|---|---|---|---|
| 输入清理 | `run_agent.py:9220-9255` | 安装安全 stdio、恢复 primary runtime、清理 surrogate 和泄漏的 memory context | 不信任外部输入，包括用户复制来的奇怪字符和历史污染 |
| 本轮状态初始化 | `run_agent.py:9256-9295` | 设置 `task_id`、重置 retry 计数、中断状态、iteration budget | 每一轮任务必须有干净的运行状态 |
| 消息初始化 | `run_agent.py:9310-9365` | 复制历史、恢复 todo、追加当前 user message | 不直接修改调用方传进来的 history |
| system prompt 缓存 | `run_agent.py:9367-9415` | 首轮构建 system prompt，续聊复用 DB 里的 prompt | 稳定 prompt 前缀有利于 Anthropic prompt cache |
| 会话开始 hook | `run_agent.py:9385-9398` | 触发 `on_session_start` | 插件可以初始化 session 级状态 |
| 上下文预压缩 | `run_agent.py:9418-9470` | 进主循环前先估算 token，太长就压缩 | 避免等 API 报错后再补救 |
| LLM 前 hook | `run_agent.py:9477-9511` | 触发 `pre_llm_call`，收集插件上下文 | memory/plugin context 注入 user message，不改 system prompt |
| 主循环控制 | `run_agent.py:9520-9600` | 检查 interrupt、消耗 budget、触发 `step_callback` | 长任务要能停止、计步、限轮 |
| 构建 API 消息 | `run_agent.py:9640-9820` | 注入 memory context、system prompt、prefill，清理消息格式 | API 请求消息和内部历史分离，避免污染持久化 |
| API 请求 hook | `run_agent.py:9924-9942` | 触发 `pre_api_request` | 适合审计、指标、限流 |
| 调用 LLM | `run_agent.py:9950-10020` | 优先 streaming，失败时降级 | streaming 不只是 UI，也用于健康检查和中断响应 |
| 响应校验与重试 | `run_agent.py:10060-11550` | 处理 invalid response、length、429、401、413、context overflow、fallback | 这是生产 Agent 最复杂也最值得学的可靠性层 |
| API 后 hook | `run_agent.py:11615-11635` | 触发 `post_api_request` | 记录耗时、usage、finish_reason、工具数量 |
| 工具调用分支 | `run_agent.py:11720-12070` | 校验工具名、JSON 参数、去重、执行工具 | 不直接相信模型生成的 tool call |
| 最终回答分支 | `run_agent.py:12080-12440` | 无工具调用时得到 final response，并处理空响应恢复 | Agent 不是拿到文本就结束，还要处理模型沉默、reasoning-only 等异常 |
| 结束与持久化 | `run_agent.py:12480-12680` | 保存 trajectory/session、统计退出原因、触发 hook、同步 memory | 每次运行都可审计、可复盘、可恢复 |

#### `run_conversation()` 和普通后端请求的区别

普通后端请求一般是：

```text
request -> service -> db/api -> response
```

Hermes 的 Agent 请求是：

```text
request
  -> 构建上下文
  -> LLM 决策
  -> 工具调用
  -> 工具结果进入上下文
  -> LLM 再决策
  -> 可能继续工具调用
  -> 最终回答
```

区别在于：普通后端的控制流主要由代码决定，Agent 的控制流有一部分交给模型决定。也因此必须多出这些工程保护：

- `max_iterations` / `iteration_budget`：防无限循环
- `valid_tool_names`：防模型幻觉工具
- JSON 参数校验：防模型生成坏参数
- `pre_tool_call` hook：防危险工具误调用
- context compression：防上下文爆掉
- retry / fallback：防 provider 不稳定
- callback：让用户知道长任务还活着
- session persistence：方便恢复和审计

#### 值得重点学习的特殊处理

1. API 消息和内部历史分离。

`messages` 是内部真实历史；`api_messages` 是发给模型的临时副本。Memory context、plugin context、prefill 都注入 `api_messages`，不会污染 `messages`。这个设计非常重要，避免“临时上下文被永久写入会话历史”。

2. `pre_llm_call` 只注入 user message，不改 system prompt。

Hermes 明确注释：system prompt 是 Hermes 的 territory，插件贡献上下文应该进 user message。这样能保持 system prompt 稳定，利于 prompt cache。

3. 工具调用前有多层防线。

模型返回工具调用后，不会马上执行，而是先：

- 修复可能的工具名
- 检查是否在 `valid_tool_names`
- 检查参数是否是合法 JSON
- 检查是否截断
- 去重 / 限制 delegate_task
- 执行前再走 `pre_tool_call` hook

这是业务 Agent 工具层最值得迁移的设计之一。

4. 空响应不是简单失败。

Hermes 对空响应有很多恢复策略：

- 已经流式输出过内容，就用已输出内容恢复
- 上一轮 content + housekeeping tool，就用上一轮内容作为最终回答
- 工具后空响应，就追加 nudge 让模型继续
- reasoning-only，就 prefill 后继续
- 多次空响应后尝试 fallback

这体现了一个生产 Agent 的现实：模型不是稳定函数，主循环要能“扶一把”。

5. retry / fallback / compression 不是外围逻辑，而是主循环的一部分。

因为 Agent 任务可能持续多轮，中间任何一次 API 调用失败都不能简单抛异常。Hermes 把错误分类、凭证刷新、上下文压缩、fallback 切换都放进循环内处理。

#### 可以迁移到自己项目的最小主循环

业务项目早期不需要复制 Hermes 的复杂度，可以先实现这个最小形态：

```python
def run_agent(user_message, history):
    messages = history + [{"role": "user", "content": user_message}]

    for step in range(max_iterations):
        callbacks.on_step(step)

        api_messages = context_manager.build(messages)
        response = llm.call(api_messages, tools=tool_registry.schemas())
        assistant = parse_response(response)

        if assistant.tool_calls:
            messages.append(assistant.to_message())

            for call in assistant.tool_calls:
                security.pre_tool_call(call)
                result = tool_executor.execute(call)
                messages.append(result.to_tool_message())

            continue

        messages.append(assistant.to_message())
        return {
            "final_response": assistant.content,
            "messages": messages,
            "completed": True,
        }

    return summarize_or_fail(messages)
```

然后逐步补齐：

- 第一阶段：工具白名单 + JSON 参数校验
- 第二阶段：callback 事件
- 第三阶段：pre/post hook
- 第四阶段：memory context 注入
- 第五阶段：retry / fallback / compression

这样迁移不会一上来就被 Hermes 的完整复杂度压垮。

4. 工具和工具名在初始化时固定下来。

`self.tools` 是给模型看的 function schema；`self.valid_tool_names` 是运行时校验模型输出用的白名单。后面模型如果幻觉出不存在的工具名，就能被拦截和纠正。

业务迁移时，工具层至少要有：

- tool schema
- tool registry
- allowed tool names
- dispatcher
- error result format

5. Memory 是可选但一等公民。

初始化里同时处理两种记忆：

- built-in memory：`MemoryStore`，类似 `MEMORY.md` / `USER.md`
- external memory provider：通过 `MemoryManager` 和 `plugins/memory`

并且 memory provider 可以把自己的 tool schema 注入 `self.tools`。这说明 Hermes 不是把记忆当成普通数据库查询，而是让记忆既可以自动注入上下文，也可以作为工具被 Agent 主动调用。

6. Context compression 是运行时基础设施。

初始化时就创建 `context_compressor` 或加载 plugin context engine，并检查模型上下文窗口是否足够。这样 `run_conversation()` 里遇到上下文变大时，能直接调用 `_compress_context()`。

对业务项目来说，早期也许可以先不用复杂压缩，但至少要预留 `ContextManager`，否则对话一长就会被模型上下文限制卡死。

7. Fallback 不是异常时临时拼出来的。

`_fallback_chain` 在初始化时就准备好，`_primary_runtime` 也在最后保存快照。这样当一轮任务中切到 fallback 后，下一轮还能恢复 primary runtime。

这是非常值得学的可靠性设计：fallback 应该是运行时策略的一部分，不是 catch 里临时换个模型名。

#### `chat()` 和 `reset_session_state()`

`chat()` 是一个很薄的便捷方法：

```text
chat(message)
  -> run_conversation(message)
  -> return result["final_response"]
```

这说明真正的能力都在 `run_conversation()`，外部如果只想简单聊天可以用 `chat()`，但 CLI/Gateway/API 这类复杂入口通常需要完整结果。

`reset_session_state()` 用于 `/new`、resume、branch 等场景，统一重置 token、cost、turn counter、context compressor 状态。这个设计值得借鉴：不要在多个入口里散落“重置会话状态”的代码，应该封装成一个明确方法。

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
