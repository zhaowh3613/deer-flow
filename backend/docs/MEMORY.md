# Memory System

The memory system provides persistent, cross-conversation context for the agent. It extracts facts and user context from conversations and injects them into future interactions.

## Architecture

```
Conversation
  │
  ▼
MemoryMiddleware (filters messages)
  │
  ▼
MemoryQueue (debounce 30s, per-thread dedup)
  │
  ▼
MemoryUpdater (LLM-based extraction)
  │
  ▼
memory.json (atomic write)
  │
  ▼
System Prompt Injection (top 15 facts + context)
```

## Components

| Component | Location | Purpose |
|-----------|----------|---------|
| `MemoryMiddleware` | `deerflow/agents/middlewares/memory_middleware.py` | Filters conversation messages and queues for update |
| `MemoryQueue` | `deerflow/agents/memory/queue.py` | Debounced update queue with per-thread deduplication |
| `MemoryUpdater` | `deerflow/agents/memory/updater.py` | LLM-based fact extraction and storage |
| `prompt.py` | `deerflow/agents/memory/prompt.py` | Prompt templates for memory updates |

## Data Structure

Stored in `backend/.deer-flow/memory.json`:

```json
{
  "userContext": {
    "workContext": "Works on DeerFlow, an AI agent system",
    "personalContext": "Prefers detailed explanations",
    "topOfMind": "Currently focused on documentation"
  },
  "history": {
    "recentMonths": "Recent project activities...",
    "earlierContext": "Earlier work history...",
    "longTermBackground": "Long-term background..."
  },
  "facts": [
    {
      "id": "fact-001",
      "content": "User prefers Python over JavaScript",
      "category": "preference",
      "confidence": 0.9,
      "createdAt": "2025-01-15T10:30:00Z",
      "source": "conversation"
    }
  ]
}
```

### Fact Categories

| Category | Description |
|----------|-------------|
| `preference` | User preferences and choices |
| `knowledge` | Domain knowledge and expertise |
| `context` | Situational context about the user |
| `behavior` | Behavioral patterns |
| `goal` | User goals and objectives |

### Fact Confidence

Facts have a confidence score from 0 to 1. Only facts above the `fact_confidence_threshold` (default: 0.7) are stored.

## Configuration

In `config.yaml`:

```yaml
memory:
  enabled: true                    # Master switch for memory system
  injection_enabled: true          # Inject memory into system prompt
  storage_path: .deer-flow/memory.json  # Path to memory file
  debounce_seconds: 30             # Wait time before processing updates
  model_name: null                 # LLM for updates (null = default model)
  max_facts: 100                   # Maximum facts to store
  fact_confidence_threshold: 0.7   # Minimum confidence to keep a fact
  max_injection_tokens: 2000       # Token limit for prompt injection
```

## Workflow

### 1. Message Filtering

`MemoryMiddleware` intercepts the conversation and filters to only user inputs and final AI responses. It queues these filtered messages for memory processing.

### 2. Debounced Queue

The `MemoryQueue` debounces updates (default 30 seconds) and deduplicates per-thread. This prevents excessive LLM calls during rapid conversation exchanges.

### 3. LLM-Based Extraction

The `MemoryUpdater` sends the filtered conversation to an LLM with a specialized prompt. The LLM extracts:

- **Context updates**: Changes to `userContext` and `history` fields
- **New facts**: Discrete facts with category, confidence, and content

### 4. Deduplication

Before storing new facts, the updater performs whitespace-normalized deduplication — it trims leading/trailing whitespace from fact content before comparing against existing facts to avoid storing duplicates.

### 5. Atomic Storage

Updates are written atomically using a temp file + rename pattern. This prevents data corruption if the process is interrupted during a write.

### 6. Prompt Injection

On the next interaction, the memory system injects the top 15 facts (ranked by confidence) plus user context into `<memory>` tags in the system prompt.

## API Endpoints

### Get Memory

```http
GET /api/memory
```

Returns the current memory data.

### Reload Memory

```http
POST /api/memory/reload
```

Forces a reload of memory data from disk (invalidates cache).

### Get Memory Config

```http
GET /api/memory/config
```

Returns the memory configuration.

### Get Memory Status

```http
GET /api/memory/status
```

Returns combined memory configuration and data.

## Cache Invalidation

Memory data is cached in memory and invalidated when the memory file's `mtime` changes. This keeps reads aligned with updates without requiring manual cache clearing.

## Testing

Focused regression coverage for the updater lives in `backend/tests/test_memory_updater.py`.

## Per-Agent Memory

The client supports `agent_name` injection to enable isolated memory. When an `agent_name` is specified, memory is stored and retrieved per-agent, allowing different agents to maintain separate memory contexts.
