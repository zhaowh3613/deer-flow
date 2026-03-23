# Sandbox System

The sandbox provides isolated execution environments for code and commands. It abstracts the execution backend so the agent uses the same interface whether running locally or in a Docker container.

## Architecture

```
Agent
  │
  ▼
Sandbox Tools (bash, ls, read_file, write_file, str_replace)
  │
  ▼
Virtual Path Translation (/mnt/user-data/* → physical paths)
  │
  ▼
┌──────────────────────────────────────────┐
│         SandboxProvider                   │
│  acquire(thread_id) → sandbox_id          │
│  get(sandbox_id) → Sandbox                │
│  release(sandbox_id)                      │
└──────────────────┬───────────────────────┘
                   │
          ┌────────┴────────┐
          ▼                 ▼
┌─────────────────┐ ┌─────────────────┐
│ LocalSandbox    │ │ AioSandbox      │
│ (filesystem)    │ │ (Docker)        │
└─────────────────┘ └─────────────────┘
```

## Components

| Component | Location | Purpose |
|-----------|----------|---------|
| `Sandbox` | `deerflow/sandbox/sandbox.py` | Abstract interface (73 lines) |
| `SandboxProvider` | `deerflow/sandbox/sandbox_provider.py` | Provider lifecycle (acquire/get/release) |
| `LocalSandbox` | `deerflow/sandbox/local/local_sandbox.py` | Filesystem-based execution |
| `LocalSandboxProvider` | `deerflow/sandbox/local/local_sandbox_provider.py` | Singleton local provider |
| `SandboxMiddleware` | `deerflow/sandbox/middleware.py` | Acquires sandbox, stores ID in state |
| Sandbox Tools | `deerflow/sandbox/tools.py` | bash, ls, read_file, write_file, str_replace |
| `AioSandbox` | `deerflow/community/aio_sandbox/aio_sandbox.py` | Docker-based isolation |
| `AioSandboxProvider` | `deerflow/community/aio_sandbox/aio_sandbox_provider.py` | Docker provider |

## Sandbox Tools

The agent interacts with the sandbox through these tools:

### `bash`

Execute shell commands with automatic virtual path translation and error handling.

### `ls`

List directory contents in tree format (max 2 levels deep).

### `read_file`

Read file contents with optional line range selection.

### `write_file`

Write or append to files. Automatically creates parent directories.

### `str_replace`

Substring replacement in files. Supports single occurrence or replace-all mode.

## Virtual Path System

The agent sees virtual paths that are transparently translated to physical locations:

| Virtual Path | Physical Path |
|--------------|---------------|
| `/mnt/user-data/workspace` | `backend/.deer-flow/threads/{thread_id}/user-data/workspace` |
| `/mnt/user-data/uploads` | `backend/.deer-flow/threads/{thread_id}/user-data/uploads` |
| `/mnt/user-data/outputs` | `backend/.deer-flow/threads/{thread_id}/user-data/outputs` |
| `/mnt/skills` | `deer-flow/skills/` |

### Path Translation Functions

- `replace_virtual_path(path)` — Translates a single virtual path to physical
- `replace_virtual_paths_in_command(command)` — Translates all virtual paths in a shell command string
- `is_local_sandbox()` — Returns `true` if `sandbox_id == "local"`

## Configuration

In `config.yaml`:

```yaml
sandbox:
  use: deerflow.sandbox.local:LocalSandboxProvider  # Local filesystem
  # Or for Docker:
  # use: deerflow.community.aio_sandbox:AioSandboxProvider
```

## Provider Lifecycle

```
SandboxProvider.acquire(thread_id)
  → Creates or reuses sandbox instance
  → Returns sandbox_id

SandboxProvider.get(sandbox_id)
  → Returns existing Sandbox instance

SandboxProvider.release(sandbox_id)
  → Cleans up sandbox resources
```

## Implementations

### LocalSandbox

- Singleton provider (one instance per process)
- Executes commands directly on the filesystem
- Path mappings translate virtual → physical paths
- Detection: `sandbox_id == "local"`

### AioSandbox (Docker)

Located in `packages/harness/deerflow/community/aio_sandbox/`:

- Docker container-based isolation
- Supports local Docker daemon and remote Docker backends
- Container info tracking via `sandbox_info.py`
- Two backend implementations:
  - `local_backend.py` — Local Docker execution
  - `remote_backend.py` — Remote Docker execution

## Thread Isolation

Each thread gets dedicated directories created by `ThreadDataMiddleware`:

```
backend/.deer-flow/threads/{thread_id}/
└── user-data/
    ├── workspace/   # Working files
    ├── uploads/     # Uploaded documents
    └── outputs/     # Generated artifacts
```

Files in `outputs/` can be served via the artifacts API endpoint.
