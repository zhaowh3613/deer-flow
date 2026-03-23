# Embedded Client (DeerFlowClient)

`DeerFlowClient` provides direct in-process access to all DeerFlow capabilities without HTTP services. It imports the same `deerflow` modules that LangGraph Server and Gateway API use, sharing configuration files and data directories.

**Location**: `packages/harness/deerflow/client.py`

## Overview

The embedded client is useful for:

- **Testing**: Run agent conversations without starting HTTP services
- **Scripting**: Build automation scripts that interact with the agent
- **Integration**: Embed DeerFlow in other Python applications
- **CLI tools**: Create custom command-line interfaces

## Basic Usage

```python
from deerflow.client import DeerFlowClient

client = DeerFlowClient()

# Synchronous chat
response = client.chat("What is the weather today?", thread_id="my-thread")
print(response)

# Streaming chat
for event in client.stream("Explain quantum computing", thread_id="my-thread"):
    if event.type == "messages-tuple":
        print(event.data)
```

## Agent Conversation

### `chat(message, thread_id)`

Synchronous conversation. Returns the final text response.

```python
response = client.chat("Hello!", thread_id="thread-123")
# Returns: "Hello! How can I help you today?"
```

### `stream(message, thread_id)`

Yields `StreamEvent` objects aligned with the LangGraph SSE protocol:

| Event Type | Description |
|------------|-------------|
| `"values"` | Full state snapshot (title, messages, artifacts) |
| `"messages-tuple"` | Per-message update (AI text, tool calls, tool results) |
| `"end"` | Stream finished |

```python
for event in client.stream("Write a function", thread_id="thread-123"):
    if event.type == "values":
        print(f"Title: {event.data.get('title')}")
    elif event.type == "messages-tuple":
        print(event.data)
    elif event.type == "end":
        print("Done!")
```

## Gateway Equivalent Methods

All methods return the same data structures as the corresponding Gateway API endpoints, validated by `TestGatewayConformance` tests.

### Models

```python
# List all models
models = client.list_models()
# {"models": [{"name": "claude-sonnet-4-20250514", "display_name": "Claude Sonnet 4", ...}]}

# Get specific model
model = client.get_model("claude-sonnet-4-20250514")
# {"name": "claude-sonnet-4-20250514", "display_name": "Claude Sonnet 4", ...}
```

### MCP Configuration

```python
# Get MCP config
config = client.get_mcp_config()
# {"mcp_servers": {"server-name": {...}}}

# Update MCP config (invalidates cached agent)
client.update_mcp_config({"my-server": {"type": "stdio", "command": "..."}})
```

### Skills

```python
# List skills
skills = client.list_skills()
# {"skills": [{"name": "skill-name", "enabled": true, ...}]}

# Get specific skill
skill = client.get_skill("my-skill")

# Enable/disable skill (invalidates cached agent)
client.update_skill("my-skill", enabled=True)

# Install skill from .skill archive
client.install_skill("/path/to/skill.skill")
```

### Memory

```python
# Get memory data
memory = client.get_memory()

# Force reload from disk
client.reload_memory()

# Get memory configuration
config = client.get_memory_config()

# Get combined status (config + data)
status = client.get_memory_status()
```

### Uploads

```python
from pathlib import Path

# Upload files (accepts Path objects, not HTTP UploadFile)
result = client.upload_files("thread-123", [Path("document.pdf")])
# {"success": true, "files": [{"filename": "document.pdf", ...}]}

# List uploads for a thread
uploads = client.list_uploads("thread-123")
# {"files": [...], "count": 2}

# Delete an upload
client.delete_upload("thread-123", "document.pdf")
```

### Artifacts

```python
# Get generated artifact
content, mime_type = client.get_artifact("thread-123", "output/result.txt")
# (b"file contents...", "text/plain")
```

## Key Differences from Gateway API

| Aspect | Gateway API | Embedded Client |
|--------|-------------|-----------------|
| Upload input | HTTP `UploadFile` | Local `Path` objects |
| Artifact output | HTTP `Response` | `(bytes, mime_type)` tuple |
| Agent invalidation | Manual | Automatic on config changes |
| Dependencies | FastAPI, HTTP server | No HTTP dependency |
| Upload validation | Multipart form | Rejects directories before copying |
| Document conversion | Standard | Reuses single worker in active event loop |

## Agent Lifecycle

- Agent is created lazily on first `chat()` or `stream()` call
- Agent is cached until configuration changes are detected
- `reset_agent()` forces recreation (e.g., after memory or skill changes)
- `update_mcp_config()` and `update_skill()` automatically invalidate the cached agent
- Supports optional `checkpointer` parameter for state persistence across turns

## Testing

- **Unit tests**: `tests/test_client.py` (77 tests including `TestGatewayConformance`)
- **Live integration tests**: `tests/test_client_live.py` (requires `config.yaml`)

### Gateway Conformance Tests

`TestGatewayConformance` validates that every dict-returning client method conforms to the corresponding Gateway Pydantic response model. Each test parses the client output through the Gateway model — if Gateway adds a required field that the client doesn't provide, Pydantic raises `ValidationError` and CI catches the drift.

Covered response models: `ModelsListResponse`, `ModelResponse`, `SkillsListResponse`, `SkillResponse`, `SkillInstallResponse`, `McpConfigResponse`, `UploadResponse`, `MemoryConfigResponse`, `MemoryStatusResponse`.
