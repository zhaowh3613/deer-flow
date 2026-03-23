# IM Channels Integration

DeerFlow supports bridging external messaging platforms to the agent system. Currently supported platforms: **Feishu (飞书)**, **Slack**, and **Telegram**.

## Architecture

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│    Feishu    │  │    Slack     │  │   Telegram   │
│   Webhook    │  │  Socket Mode │  │   Bot API    │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       ▼                 ▼                 ▼
┌──────────────────────────────────────────────────┐
│               MessageBus (Pub/Sub)               │
│  InboundMessage → Queue → ChannelManager         │
│  OutboundMessage → Callbacks → Channels          │
└──────────────────────┬───────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────┐
│             ChannelManager (Dispatcher)           │
│  - Creates threads via langgraph-sdk              │
│  - Routes commands (/new, /status, /help)         │
│  - Streams responses (Feishu) or waits (Slack)    │
└──────────────────────┬───────────────────────────┘
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
┌─────────────────┐      ┌─────────────────┐
│  LangGraph      │      │  Gateway API    │
│  Server (2024)  │      │  (8001)         │
│  Agent runtime  │      │  Aux commands   │
└─────────────────┘      └─────────────────┘
```

## Components

| Component | File | Purpose |
|-----------|------|---------|
| `MessageBus` | `app/channels/message_bus.py` | Async pub/sub hub for inbound/outbound messages |
| `Store` | `app/channels/store.py` | JSON-file persistence mapping channel conversations to thread IDs |
| `ChannelManager` | `app/channels/manager.py` | Core dispatcher: creates threads, routes commands, manages responses |
| `Channel` (base) | `app/channels/base.py` | Abstract base class with start/stop/send lifecycle |
| `ChannelService` | `app/channels/service.py` | Manages lifecycle of all configured channels |
| `FeishuChannel` | `app/channels/feishu.py` | Feishu platform implementation |
| `SlackChannel` | `app/channels/slack.py` | Slack platform implementation |
| `TelegramChannel` | `app/channels/telegram.py` | Telegram platform implementation |

## Configuration

Configure channels in `config.yaml`:

```yaml
channels:
  langgraph_url: "http://localhost:2024"  # LangGraph Server URL
  gateway_url: "http://localhost:8001"    # Gateway API URL

  feishu:
    app_id: "your-app-id"
    app_secret: "your-app-secret"

  slack:
    bot_token: "xoxb-your-bot-token"
    app_token: "xapp-your-app-token"

  telegram:
    bot_token: "your-telegram-bot-token"
```

## Message Flow

### Chat Messages

**Feishu (streaming)**:
1. User sends message → Feishu webhook → `FeishuChannel`
2. `MessageBus.publish_inbound()` queues the message
3. `ChannelManager._dispatch_loop()` processes the queue
4. Look up thread ID in store (or create new thread via `client.threads.create()`)
5. Stream response via `client.runs.stream(["messages-tuple", "values"])`
6. Accumulate AI text from streaming events
7. Publish outbound updates with `is_final=False` (incremental) and `is_final=True` (final)
8. Feishu channel sends one running reply card up front, then patches the same card for each update

**Slack & Telegram (wait mode)**:
1. User sends message → Platform API → Channel implementation
2. `MessageBus.publish_inbound()` queues the message
3. `ChannelManager._dispatch_loop()` processes the queue
4. Look up or create thread on LangGraph Server
5. Wait for complete response via `client.runs.wait()`
6. Extract final response → publish single outbound message
7. Channel sends reply to platform

### Commands

Channels support built-in commands:

| Command | Description |
|---------|-------------|
| `/new` | Start a new conversation thread |
| `/status` | Show current thread status |
| `/models` | List available models |
| `/memory` | Show memory status |
| `/help` | Display help information |

Commands are handled locally by the `ChannelManager` or routed to the Gateway API for data queries.

### Thread Mapping

The `Store` component persists the mapping between channel conversations and DeerFlow thread IDs:

- **Key format**: `channel_name:chat_id` for root conversations, `channel_name:chat_id:topic_id` for threaded conversations
- **Storage**: JSON file on disk
- **Lookup**: On each inbound message, the store is checked to find an existing thread or create a new one

## Platform-Specific Details

### Feishu (飞书)

- Uses webhook-based event subscription
- Card-based rich message rendering
- Tracks running card `message_id` in memory and patches the same card in place
- Card JSON sets `config.update_multi=true` for Feishu's patch API requirement
- Supports incremental streaming updates

### Slack

- Uses Socket Mode (`app_token`) for real-time events
- Uses Bot Token (`bot_token`) for sending messages
- Wait-based response (non-streaming)

### Telegram

- Uses Telegram Bot API with long polling
- Wait-based response (non-streaming)

## Service Lifecycle

The `ChannelService` manages the lifecycle of all configured channels:

1. On Gateway startup (`app/gateway/app.py` lifespan handler), `start_channel_service()` is called
2. Each configured channel is started (webhook/socket connections established)
3. `ChannelManager` dispatch loop begins consuming inbound messages
4. On shutdown, all channels are stopped gracefully
