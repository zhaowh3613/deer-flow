# Middleware Chain

The middleware chain processes every agent interaction in a strict, ordered sequence. Each middleware can modify state before and/or after the LLM call.

## Execution Order

Middlewares are assembled in `deerflow/agents/lead_agent/agent.py` via `_build_middlewares()`. Order is critical — some middlewares depend on state set by earlier ones.

```
Request
  │
  ├─ 1.  ThreadDataMiddleware      (creates per-thread directories)
  ├─ 2.  UploadsMiddleware         (injects uploaded files)
  ├─ 3.  SandboxMiddleware         (acquires sandbox)
  ├─ 4.  DanglingToolCallMiddleware (handles orphaned tool calls)
  ├─ 5.  SummarizationMiddleware   (reduces context if needed)   [optional]
  ├─ 6.  TodoListMiddleware        (task tracking)               [optional, plan_mode]
  ├─ 7.  TitleMiddleware           (auto-generates title)
  ├─ 8.  MemoryMiddleware          (queues for memory update)
  ├─ 9.  ViewImageMiddleware       (injects base64 images)       [optional, vision]
  ├─ 10. DeferredToolFilterMiddleware (hides expensive tools)     [optional, tool_search]
  ├─ 11. SubagentLimitMiddleware   (enforces concurrency limit)  [optional, subagent]
  ├─ 12. LoopDetectionMiddleware   (breaks repetitive loops)
  └─ 13. ClarificationMiddleware   (intercepts clarification)    [MUST BE LAST]
  │
  ▼
LLM Call
```

## Middleware Details

### 1. ThreadDataMiddleware

**Location**: `deerflow/agents/middlewares/thread_data_middleware.py`

Creates per-thread directories for user data isolation:
```
backend/.deer-flow/threads/{thread_id}/user-data/
├── workspace/   # Working directory
├── uploads/     # Uploaded files
└── outputs/     # Generated outputs
```

Must be first because other middlewares depend on these directories existing.

### 2. UploadsMiddleware

**Location**: `deerflow/agents/middlewares/uploads_middleware.py`

Tracks newly uploaded files and injects them into the conversation. When files are uploaded via the API, this middleware makes the agent aware of them by adding file information to the message context.

### 3. SandboxMiddleware

**Location**: `deerflow/sandbox/middleware.py`

Acquires a sandbox instance via `SandboxProvider.acquire(thread_id)` and stores the `sandbox_id` in thread state. The sandbox provides isolated execution for code and commands.

### 4. DanglingToolCallMiddleware

**Location**: `deerflow/agents/middlewares/dangling_tool_call_middleware.py`

Handles missing tool responses that can occur when a user interrupts an agent mid-execution. Injects placeholder `ToolMessage` responses for any `AIMessage` tool calls that lack corresponding responses, preventing the LLM from seeing incomplete tool call chains.

### 5. SummarizationMiddleware (optional)

**Location**: `deerflow/agents/middlewares/summarization_middleware.py`

Activated when `summarization.enabled` is `true` in config. Reduces conversation context when approaching token limits by summarizing older messages while keeping recent ones. Trigger types: tokens, messages, or fraction of max input.

See [summarization.md](summarization.md) for configuration details.

### 6. TodoListMiddleware (optional)

**Location**: `deerflow/agents/middlewares/todo_middleware.py`

Active when `is_plan_mode` is `true` in runtime config. Provides the `write_todos` tool for task tracking. Enforces one task `in_progress` at a time with real-time status updates.

See [plan_mode_usage.md](plan_mode_usage.md) for details.

### 7. TitleMiddleware

**Location**: `deerflow/agents/middlewares/title_middleware.py`

Auto-generates a thread title after the first complete exchange (user message + AI response). Normalizes structured message content (lists, blocks) before prompting the title model to produce a concise title.

### 8. MemoryMiddleware

**Location**: `deerflow/agents/middlewares/memory_middleware.py`

Filters conversation messages to user inputs and final AI responses, then queues them for asynchronous memory update via the `MemoryQueue`.

See [MEMORY.md](MEMORY.md) for details.

### 9. ViewImageMiddleware (optional)

**Location**: `deerflow/agents/middlewares/view_image_middleware.py`

Active only for models with `supports_vision: true`. Processes images referenced in the conversation by reading them as base64 data and injecting them into the state before the LLM call.

### 10. DeferredToolFilterMiddleware (optional)

**Location**: `deerflow/agents/middlewares/deferred_tool_filter_middleware.py`

Active when tool search is enabled. Hides expensive/deferred tool schemas from the model to reduce prompt size. Tools are only revealed when the model explicitly searches for them via the tool search tool.

### 11. SubagentLimitMiddleware (optional)

**Location**: `deerflow/agents/middlewares/subagent_limit_middleware.py`

Active when `subagent_enabled` is `true`. Runs in the `after_model` phase. If the model's response contains more `task` tool calls than `MAX_CONCURRENT_SUBAGENTS` allows, excess calls are truncated.

### 12. LoopDetectionMiddleware

**Location**: `deerflow/agents/middlewares/loop_detection_middleware.py`

Detects and breaks repetitive tool call loops where the agent makes the same tool calls repeatedly without progress.

### 13. ClarificationMiddleware (MUST BE LAST)

**Location**: `deerflow/agents/middlewares/clarification_middleware.py`

Intercepts `ask_clarification` tool calls and interrupts the agent loop via `Command(goto=END)`. Must be last because it can terminate the agent's turn, and all other processing must complete first.

## Conditional Activation

Several middlewares are conditionally included based on configuration:

| Middleware | Condition |
|------------|-----------|
| SummarizationMiddleware | `summarization.enabled` in config |
| TodoListMiddleware | `is_plan_mode` in runtime config |
| ViewImageMiddleware | Model has `supports_vision: true` |
| DeferredToolFilterMiddleware | `tool_search` enabled in config |
| SubagentLimitMiddleware | `subagent_enabled` in runtime config |
