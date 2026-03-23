# Model Factory

The model factory creates LLM instances from configuration. It supports multiple providers with features like thinking mode, vision support, and environment variable resolution.

## Overview

**Location**: `packages/harness/deerflow/models/factory.py`

```python
from deerflow.models import create_chat_model

model = create_chat_model("claude-sonnet-4-20250514", thinking_enabled=True)
```

## Configuration

Models are defined in `config.yaml`:

```yaml
models:
  - name: claude-sonnet-4-20250514
    display_name: Claude Sonnet 4
    use: langchain_anthropic:ChatAnthropic
    supports_thinking: true
    supports_vision: true
    model: claude-sonnet-4-20250514
    api_key: $ANTHROPIC_API_KEY
    max_tokens: 16384

  - name: gpt-4o
    display_name: GPT-4o
    use: langchain_openai:ChatOpenAI
    supports_vision: true
    model: gpt-4o
    api_key: $OPENAI_API_KEY
```

### Model Config Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique model identifier |
| `display_name` | No | Human-readable name |
| `use` | Yes | Python class path (e.g., `langchain_anthropic:ChatAnthropic`) |
| `model` | Yes | Model ID passed to the provider |
| `supports_thinking` | No | Enable extended thinking support |
| `supports_vision` | No | Enable image understanding |
| `when_thinking_enabled` | No | Override fields when thinking is active |
| `use_responses_api` | No | Use OpenAI `/v1/responses` endpoint |
| `output_version` | No | API output version |
| `api_key` | No | API key (supports `$ENV_VAR` syntax) |
| `max_tokens` | No | Maximum output tokens |

## Environment Variable Resolution

Config values starting with `$` are resolved as environment variables:

```yaml
api_key: $ANTHROPIC_API_KEY  # Resolved from os.environ["ANTHROPIC_API_KEY"]
```

## Provider Implementations

| Provider | Location | Description |
|----------|----------|-------------|
| Claude | `deerflow/models/claude_provider.py` | Anthropic Claude models |
| OpenAI Codex | `deerflow/models/openai_codex_provider.py` | OpenAI Codex Responses API |
| DeepSeek | `deerflow/models/patched_deepseek.py` | DeepSeek model patches |
| MiniMax | `deerflow/models/patched_minimax.py` | MiniMax model patches |

### Credential Management

`deerflow/models/credential_loader.py` handles API key loading and validation.

## Thinking Mode

When `thinking_enabled=True` and the model has `supports_thinking: true`:

1. The `when_thinking_enabled` overrides are applied (e.g., different `max_tokens`)
2. The model is configured to use extended thinking capabilities
3. This is a runtime flag passed via `config.configurable.thinking_enabled`

```yaml
models:
  - name: claude-sonnet-4-20250514
    supports_thinking: true
    max_tokens: 16384
    when_thinking_enabled:
      max_tokens: 32768  # Higher limit when thinking
```

## Vision Support

Models with `supports_vision: true` enable:

- `ViewImageMiddleware` — Processes images in conversation
- `view_image` tool — Added to the agent's toolset
- Base64 image injection into state before LLM calls

## Runtime Model Selection

The model is selected at runtime via `config.configurable.model_name`:

```python
config = {
    "configurable": {
        "model_name": "claude-sonnet-4-20250514",
        "thinking_enabled": True
    }
}
```

## Missing Provider Hints

If a model's provider module is not installed, the reflection resolver surfaces an actionable install hint. For example, if `langchain-google-genai` is missing:

```
ModuleNotFoundError: No module named 'langchain_google_genai'
Hint: uv add langchain-google-genai
```

## API Endpoints

### List Models

```http
GET /api/models
```

Returns all configured models with their display names and capabilities.

### Get Model

```http
GET /api/models/{name}
```

Returns details for a specific model.

## LangSmith Tracing

The model factory integrates with LangSmith for tracing. When LangSmith is configured, all LLM calls are automatically traced for debugging and monitoring.
