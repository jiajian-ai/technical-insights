# Codex App Server 的会话读取与模型存储

在开源 Codex App Server 中，按 ID 读取一条会话对应 JSON-RPC 方法 `thread/read`。它返回线程元数据，包括模型标识 `thread.model`。**已保存的模型选择归各自的线程所有，按 `thread.id` 存储。项目和用户配置也能设置 `model`，这两层提供默认值。**

本文依据 2026-11-30 核对的 `openai/codex` `main` 源码（`39e7013`），以本地 App Server 的持久化实现为例。[源码版本](https://github.com/openai/codex/commit/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c)

## 1. 读取会话

`thread/read` 接收必填的 `threadId` 和可选的 `includeTurns`。省略 `includeTurns` 时默认只读会话摘要，`turns` 返回 `[]`。如果线程当前未加载，读取摘要后仍保持 `notLoaded`。下面是一次摘要查询，示例按 App Server 的线协议省略 `jsonrpc` 字段。[协议说明](https://learn.chatgpt.com/docs/app-server#protocol)

```json
{
  "id": 19,
  "method": "thread/read",
  "params": {
    "threadId": "01a224e3-3600-785e-8eb9-c461e2aad080",
    "includeTurns": false
  }
}
```

下面是公开协议下的示例响应。此例读取一条已落盘、当前未加载的线程，`model` 来自最近一次持久化的记录。

```json
{
  "id": 19,
  "result": {
    "thread": {
      "id": "01a224e3-3600-785e-8eb9-c461e2aad080",
      "sessionId": "01a224e3-3600-785e-8eb9-c461e2aad080",
      "forkedFromId": null,
      "parentThreadId": null,
      "preview": "梳理模型选择逻辑",
      "ephemeral": false,
      "section": null,
      "sectionEnteredAt": null,
      "projectId": null,
      "historyMode": "paginated",
      "modelProvider": "openai",
      "model": "gpt-6.2-sol",
      "reasoningEffort": "medium",
      "createdAt": 1795915200,
      "updatedAt": 1795915260,
      "recencyAt": 1795915260,
      "status": { "type": "notLoaded" },
      "path": "C:\\Users\\example\\.codex\\sessions\\2026\\11\\29\\rollout-2026-11-29T09-20-00-01a224e3-3600-785e-8eb9-c461e2aad080.jsonl",
      "cwd": "D:\\rustCAC\\CodeAgentCore",
      "cliVersion": "0.172.0",
      "originator": null,
      "source": "cli",
      "threadSource": null,
      "agentNickname": null,
      "agentRole": null,
      "gitInfo": null,
      "name": "模型选择逻辑",
      "turns": []
    }
  }
}
```

| 字段 | 含义 |
| --- | --- |
| `id`、`sessionId` | `id` 标识本条线程，也是读取和存储使用的键。`sessionId` 在协议中用于关联同一会话树的线程。 |
| `parentThreadId`、`forkedFromId` | 分别表示子代理的父线程和分叉来源。 |
| `projectId`、`section`、`sectionEnteredAt` | 线程的项目归属、分组和进入当前分组的时间。 |
| `name`、`preview` | 会话标题和预览。预览通常来自第一条用户消息。 |
| `status`、`ephemeral` | 运行状态和是否为临时线程。状态可以是 `notLoaded`、`idle`、`systemError` 或带 `activeFlags` 的 `active`。 |
| `createdAt`、`updatedAt`、`recencyAt` | 创建、更新和用于排序的时间，以 Unix 秒表示。 |
| `model`、`modelProvider`、`reasoningEffort` | 模型标识、模型提供方和推理强度。 |
| `cwd`、`path`、`gitInfo` | 工作目录、线程在磁盘上的路径和 Git 元数据。`path` 是可空字段，协议标记为不稳定。 |
| `source`、`threadSource`、`originator`、`cliVersion` | 会话的创建来源、可选的来源分类、创建时记录的发起方和 CLI 版本。 |
| `agentNickname`、`agentRole` | 子代理昵称和角色。 |
| `historyMode`、`turns` | 历史存储模式和此次响应加载的轮次。 |

对持久线程，`includeTurns: true` 可以展开历史轮次及其 items。临时线程会拒绝 `includeTurns: true`。分页线程的这种全量读取方式已弃用，可改用 `thread/turns/list` 和 `thread/items/list`。符合条件的本地持久线程还可以返回实验性字段 `result.readState`，表示已读状态。[官方读取与分页文档](https://learn.chatgpt.com/docs/app-server#read-a-stored-thread-without-resuming) · [临时线程的请求校验](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server/src/request_processors/thread_processor.rs#L3390-L3404) · [请求与响应类型](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L1833-L1854) · [公开 `Thread` 类型](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server-protocol/schema/typescript/v2/Thread.ts#L14-L104)

`thread/read` 的 `status.activeFlags` 可以包含 `waitingOnApproval`，表示线程当前正在等审批。审批策略 `approvalPolicy`、审批方 `approvalsReviewer` 和沙箱配置 `sandbox` 随 `thread/start` 或 `thread/resume` 在响应外层返回。启用实验性协议后，已加载线程还可能返回 `thread.canAcceptDirectInput`，表示能否直接向该线程发起一轮。[状态定义](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L1810-L1831) · [恢复响应](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L464-L496) · [直接输入能力字段](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server-protocol/src/protocol/v2/thread_data.rs#L279-L282)

## 2. 模型标识的读写和恢复

`thread.model` 是可空的模型标识字符串，例如 `gpt-6.2-sol`，provider 单独保存在 `thread.modelProvider`。线程已加载时，`thread/read` 使用内存里的当前线程配置。线程未加载时，它读取最近持久化的值，缺失时返回 `null`。`model/list` 的目录条目同时有 `id` 和 `model` 两个字段，会话保存的是模型标识 `model`。公开的 `Turn` 对象暴露轮次 ID、状态、时间和 items，`thread.model` 的语义是线程配置。[字段定义](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server-protocol/src/protocol/v2/thread_data.rs#L245-L253) · [已加载线程读取](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server/src/request_processors/thread_processor.rs#L3390-L3429) · [未加载线程字段映射](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server/src/request_processors/thread_processor.rs#L6951-L6959) · [模型目录字段映射](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server/src/models.rs#L15-L20)

### 本地写入以线程为单位

本地持久化使用同一个 `thread.id` 定位两份数据。**JSONL 保存这条线程已持久化的事件，SQLite 的 `threads` 表每条线程一行，保存可直接查询的最新元数据。** 行内的 `rollout_path` 指向这条线程当前使用的 JSONL。普通新线程的路径在 `$CODEX_HOME/sessions/YYYY/MM/DD/` 下，文件名带有线程 ID。对分页线程执行 `thread/revert` 时，Codex 会切换到新的日志文件，原来的线程 ID 保持不变。[本地存储的职责](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/thread-store/src/local/mod.rs#L143-L155) · [日志路径](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/rollout/src/recorder.rs#L1668-L1689) · [线程与日志文件的映射](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/thread-store/src/local/thread_rollout_resolver.rs#L23-L34)

一次写入大致经过以下步骤。

1. **定位线程自己的日志。** 运行时用 `thread.id` 找到日志写入器，在对应的 JSONL 末尾追加事件。首次持久化时会写入 `SessionMeta`，其中包括线程标识、工作目录和 provider 等初始信息。[追加入口](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/thread-store/src/live_thread.rs#L239-L281) · [本地日志写入器](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/thread-store/src/local/live_writer.rs#L539-L567) · [会话头提取](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/state/src/extract.rs#L91-L132)
2. **从新事件提取模型字段。** 写入一轮的 `TurnContext` 时，取其中的 `model` 和 `effort`。写入 `ThreadSettingsApplied` 时，取设置快照里的 `model`、`model_provider_id` 和 `reasoning_effort`。[事件转元数据](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/thread-store/src/thread_metadata_sync.rs#L277-L307) · [线程设置快照提取](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/thread-store/src/thread_metadata_sync.rs#L353-L365)
3. **把最新值同步到 SQLite。** 元数据更新仍带着原来的 `thread.id`，所以换模型时会更新这条线程已有的行。比如，线程 A 的 `model` 从 `gpt-6.2-sol` 改成 `gpt-6.2-astra`，数据库更新的是 A 的同一行。换模前后的事件仍可从 A 的日志里追溯，同一项目下线程 B 的行照常保留自己的模型值。追加 JSONL 和更新 SQLite 是两次独立写入。Codex 支持从日志回填或修复状态索引。[按 ID 同步元数据](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/thread-store/src/live_thread.rs#L364-L389) · [SQLite 写入](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/state/src/runtime/threads.rs#L950-L1019) · [从日志校对状态库](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/rollout/src/state_db.rs#L484-L544)

新线程可以先在内存中存在，实际持久化时才创建日志。单独调用 `thread/settings/update` 时，设置被接受和日志写入是两个时点。对还没有落盘的线程，这条设置事件本身不会创建日志。[回复和事件的顺序](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/core/src/session/handlers.rs#L836-L871) · [事件写入条件](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/core/src/session/mod.rs#L3058-L3070)

![Codex 线程的模型和推理强度切换时序图](https://raw.githubusercontent.com/jiajian-ai/technical-insights/845e53e600305fff502e03a6a1034eb270f3c253/%E6%B4%9E%E5%AF%9F/2026/11/assets/codex-thread-settings-sequence.png)

### SQLite 如何管理线程

状态库通常是 `$CODEX_HOME/state_5.sqlite`，SQLite 目录可单独配置。Codex 打开数据库时执行迁移。最初的 `0001_threads.sql` 建立 `threads` 表，并定义 `id TEXT PRIMARY KEY`、日志路径、provider、工作目录、标题和时间等字段。`0020_threads_model_reasoning_effort.sql` 后续增加可空的 `model` 和 `reasoning_effort`。下面把两次迁移合起来，只列出本节涉及的主要列。[文件名](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/state/src/sqlite.rs#L50-L55) · [目录配置](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/core/src/config/mod.rs#L4567-L4585) · [初始建表](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/state/migrations/0001_threads.sql#L1-L25) · [模型字段迁移](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/state/migrations/0020_threads_model_reasoning_effort.sql#L1-L2)

```sql
CREATE TABLE threads (
    id               TEXT PRIMARY KEY,
    rollout_path     TEXT NOT NULL,
    model_provider   TEXT NOT NULL,
    model            TEXT,
    reasoning_effort TEXT,
    cwd              TEXT NOT NULL,
    title            TEXT NOT NULL,
    created_at       INTEGER NOT NULL,
    updated_at       INTEGER NOT NULL,
    archived         INTEGER NOT NULL DEFAULT 0
);
```

- **按线程更新。** 写入使用 `INSERT ... ON CONFLICT(id) DO UPDATE`。遇到已存在的 `id`，就更新该行的 `model`、`model_provider` 和 `reasoning_effort` 等字段。`project_id` 后续作为可空外键加入，用于表示项目归属。主键仍是线程 `id`。[写入语句](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/state/src/runtime/threads.rs#L950-L1019) · [项目外键](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/state/migrations/0049_projects.sql#L23-L30)
- **按线程查详情，按索引列会话。** 未加载线程的摘要可以按 ID 从 `threads` 读取最近保存的模型。会话列表则可以使用归档状态、工作目录和时间组成的索引筛选、排序。[摘要读取](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/thread-store/src/local/read_thread.rs#L103-L179) · [列表索引](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/state/migrations/0027_threads_cwd_sort_indexes.sql#L1-L2)
- **分页历史单独管理。** 分页历史还可以从 JSONL 建出独立的 `thread_history_1.sqlite`，用 `thread_turns` 和 `thread_items` 存取轮次和内容。线程的模型设置仍从状态库的 `threads` 行读取。[分页历史建表](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/state/thread_history_migrations/0001_thread_history.sql#L1-L38) · [从日志更新分页历史](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/thread-store/src/local/live_writer.rs#L569-L593)

### 模型默认值与恢复

| 作用域 | 模型值用在哪里 |
| --- | --- |
| 线程 | 已保存的选择跟随 `thread.id`。从磁盘 `thread/resume` 时，如果请求没有显式的模型相关覆盖，会优先取线程保存的模型和推理强度。 |
| 项目 | 受信任项目的 `.codex/config.toml` 可以设置默认 `model`。 |
| 用户 | 本机 `$CODEX_HOME/config.toml`（通常是 `~/.codex/config.toml`）可以设置用户默认 `model`，受信任项目的默认值优先。 |

例如，用户默认模型是 `gpt-6.2-sol`，某个项目把默认模型设为 `gpt-6.2-astra`。在该项目新建会话时，如果没有更高优先级的模型覆盖，就会用项目默认值。若某条旧会话上次保存的是 `gpt-6.2-sol`，随后从磁盘恢复该会话时，仍可继续用它自己的已保存模型。[配置优先级](https://learn.chatgpt.com/docs/config-file/config-basic#configuration-precedence) · [恢复时的模型合并逻辑](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server/src/request_processors/thread_processor.rs#L305-L371)

## 3. 切换模型的作用域

| 入口 | 生效范围 |
| --- | --- |
| `turn/start.model` | 当前轮，以及该线程后续轮次。 |
| 实验性 `thread/settings/update.model` | 同一线程的后续轮次。 |
| 终端 `/model <model-id>` | 当前线程。 |
| 本地终端模型选择器中的 `default` 操作 | 同步当前线程，并写入用户默认值。 |

[轮次启动参数](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server-protocol/src/protocol/v2/turn.rs#L266-L268) · [线程设置参数](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L274-L294) · [终端 `/model` 命令](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/tui/src/chatwidget/model_command.rs#L152-L177) · [保存用户默认模型](https://github.com/openai/codex/blob/39e7013b3fe7639f6f64e5dd3c0f9ed16729dc4c/codex-rs/tui/src/app/model_defaults.rs#L22-L65)
