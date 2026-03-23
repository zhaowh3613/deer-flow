# Subagent System

The subagent system enables the lead agent to delegate complex, independent tasks to specialized background agents. This provides parallel execution and task isolation.

## Overview

```
Lead Agent
  │
  ├── task("Research topic A", subagent_type="general-purpose")
  ├── task("Run build script", subagent_type="bash")
  └── task("Analyze data", subagent_type="general-purpose")
        │
        ▼
  SubagentExecutor (dual thread pools)
  ┌─────────────────────────────┐
  │  Scheduler Pool (3 workers) │
  │  Execution Pool (3 workers) │
  └─────────────────────────────┘
        │
        ▼
  SSE Events → Lead Agent
```

## Architecture

### Components

| Component | Location | Purpose |
|-----------|----------|---------|
| `executor.py` | `deerflow/subagents/executor.py` | Background execution engine with dual thread pools |
| `registry.py` | `deerflow/subagents/registry.py` | Agent registry for subagent type lookup |
| `config.py` | `deerflow/subagents/config.py` | SubagentConfig with tool filtering and model selection |

### Built-in Agents

| Agent Type | File | Description |
|------------|------|-------------|
| `general-purpose` | `deerflow/subagents/builtins/general_purpose.py` | All tools except `task` (prevents recursive delegation) |
| `bash` | `deerflow/subagents/builtins/bash_agent.py` | Command-line specialist with bash-focused tools |

## Configuration

Enable subagents in `config.yaml`:

```yaml
subagents:
  enabled: true
```

Runtime configuration via `config.configurable`:

```python
config = {
    "configurable": {
        "subagent_enabled": True  # Enable task delegation tool
    }
}
```

### Concurrency Limits

- **MAX_CONCURRENT_SUBAGENTS**: 3 (enforced by `SubagentLimitMiddleware`)
- **Timeout**: 15 minutes per subagent execution
- **Thread Pools**: Scheduler pool (3 workers) + Execution pool (3 workers)

## Execution Flow

1. Lead agent calls `task()` tool with description, prompt, and optional `subagent_type`
2. `SubagentExecutor` submits task to scheduler thread pool
3. Scheduler dispatches to execution thread pool
4. Background thread creates a subagent with minimal tools (no `task` tool to prevent recursion)
5. Subagent processes the task (up to 15-minute timeout)
6. Results polled every 5 seconds, sent via SSE events
7. Lead agent receives the final result message

### SSE Events

| Event | Description |
|-------|-------------|
| `task_started` | Subagent has been created and started |
| `task_running` | Subagent is actively processing |
| `task_completed` | Task finished successfully |
| `task_failed` | Task encountered an error |
| `task_timed_out` | Task exceeded 15-minute limit |

### Status Lifecycle

```
PENDING → RUNNING → COMPLETED
                  → FAILED
                  → TIMED_OUT
```

## The `task` Tool

The `task` tool is the interface the lead agent uses to delegate work:

```python
task(
    description: str,    # Short task description
    prompt: str,         # Detailed instructions for the subagent
    subagent_type: str,  # "general-purpose" or "bash" (default: "general-purpose")
    max_turns: int       # Maximum conversation turns (optional)
)
```

### When to Use Subagents

- **Independent research tasks** that don't depend on each other
- **Long-running operations** (builds, data processing)
- **Parallel workflows** where multiple tasks can run simultaneously
- **Isolated execution** where task failure shouldn't affect the main conversation

### Limitations

- Subagents cannot delegate to other subagents (no `task` tool available)
- Maximum 3 concurrent subagents (excess tool calls are truncated by `SubagentLimitMiddleware`)
- 15-minute timeout per execution
- Subagents have their own tool set but share the same sandbox and thread context

## Middleware Integration

### SubagentLimitMiddleware

Located in `deerflow/agents/middlewares/subagent_limit_middleware.py`.

This middleware runs in the `after_model` phase and truncates excess `task` tool calls from the model's response if they exceed `MAX_CONCURRENT_SUBAGENTS`. It is only active when `subagent_enabled` is `True` in the runtime config.

## SubagentResult

```python
@dataclass
class SubagentResult:
    task_id: str
    trace_id: str
    status: SubagentStatus  # PENDING | RUNNING | COMPLETED | FAILED | TIMED_OUT
    result: str | None
    error: str | None
    started_at: datetime
    completed_at: datetime | None
    ai_messages: list  # AI messages generated during execution
```
