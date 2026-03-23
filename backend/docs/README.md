# Documentation

This directory contains detailed documentation for the DeerFlow backend.

## Quick Links

| Document | Description |
|----------|-------------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | System architecture overview |
| [API.md](API.md) | Complete API reference |
| [CONFIGURATION.md](CONFIGURATION.md) | Configuration options |
| [SETUP.md](SETUP.md) | Quick setup guide |

## Core Systems

| Document | Description |
|----------|-------------|
| [MIDDLEWARE.md](MIDDLEWARE.md) | Middleware chain (order, details, conditional activation) |
| [SANDBOX.md](SANDBOX.md) | Sandbox execution system (local, Docker, virtual paths) |
| [MODELS.md](MODELS.md) | Model factory (providers, thinking, vision) |
| [MEMORY.md](MEMORY.md) | Memory system (extraction, storage, injection) |
| [SUBAGENTS.md](SUBAGENTS.md) | Subagent delegation (execution, concurrency, SSE events) |
| [SKILLS.md](SKILLS.md) | Skills system (creation, loading, installation) |
| [CLIENT.md](CLIENT.md) | Embedded Python client (DeerFlowClient) |
| [CHANNELS.md](CHANNELS.md) | IM channels (Feishu, Slack, Telegram) |

## Feature Documentation

| Document | Description |
|----------|-------------|
| [FILE_UPLOAD.md](FILE_UPLOAD.md) | File upload functionality |
| [PATH_EXAMPLES.md](PATH_EXAMPLES.md) | Path types and usage examples |
| [summarization.md](summarization.md) | Context summarization feature |
| [plan_mode_usage.md](plan_mode_usage.md) | Plan mode with TodoList |
| [AUTO_TITLE_GENERATION.md](AUTO_TITLE_GENERATION.md) | Automatic title generation |
| [MCP_SERVER.md](MCP_SERVER.md) | MCP server configuration |

## Architecture & Design

| Document | Description |
|----------|-------------|
| [HARNESS_APP_SPLIT.md](HARNESS_APP_SPLIT.md) | Harness/App architecture split design |
| [APPLE_CONTAINER.md](APPLE_CONTAINER.md) | Apple Container support (macOS) |

## Development

| Document | Description |
|----------|-------------|
| [TESTING.md](TESTING.md) | Testing guide and best practices |
| [TODO.md](TODO.md) | Planned features and known issues |

## Getting Started

1. **New to DeerFlow?** Start with [SETUP.md](SETUP.md) for quick installation
2. **Configuring the system?** See [CONFIGURATION.md](CONFIGURATION.md)
3. **Understanding the architecture?** Read [ARCHITECTURE.md](ARCHITECTURE.md)
4. **Building integrations?** Check [API.md](API.md) for API reference
5. **Embedding in Python?** See [CLIENT.md](CLIENT.md) for the embedded client

## Document Organization

```
docs/
├── README.md                  # This file - documentation index
├── ARCHITECTURE.md            # System architecture
├── API.md                     # API reference
├── CONFIGURATION.md           # Configuration guide
├── SETUP.md                   # Setup instructions
├── MIDDLEWARE.md               # Middleware chain
├── SANDBOX.md                  # Sandbox system
├── MODELS.md                   # Model factory
├── MEMORY.md                   # Memory system
├── SUBAGENTS.md                # Subagent delegation
├── SKILLS.md                   # Skills system
├── CLIENT.md                   # Embedded Python client
├── CHANNELS.md                 # IM channels integration
├── FILE_UPLOAD.md             # File upload feature
├── PATH_EXAMPLES.md           # Path usage examples
├── summarization.md           # Summarization feature
├── plan_mode_usage.md         # Plan mode feature
├── AUTO_TITLE_GENERATION.md   # Title generation
├── MCP_SERVER.md              # MCP server setup
├── HARNESS_APP_SPLIT.md       # Architecture split design
├── APPLE_CONTAINER.md         # Apple Container support
├── TESTING.md                  # Testing guide
└── TODO.md                    # Roadmap and issues
```
