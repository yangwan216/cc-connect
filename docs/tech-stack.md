# Tech Stack

## Core

| Category | Technology |
|----------|-----------|
| **Language** | Go 1.24.2 |
| **Build** | GNU Make (multi-platform cross-compilation) |
| **Configuration** | TOML ([BurntSushi/toml](https://github.com/BurntSushi/toml)) |
| **Distribution** | npm package + binary releases (Linux/macOS/Windows, amd64/arm64) |

## Go Dependencies

| Dependency | Purpose |
|------------|---------|
| [creack/pty](https://github.com/creack/pty) | Pseudo-terminal for bidirectional agent I/O |
| [gorilla/websocket](https://github.com/gorilla/websocket) | WebSocket connectivity (QQ, QQ Bot, Feishu) |
| [robfig/cron/v3](https://github.com/robfig/cron) | Cron job scheduling |
| [larksuite/oapi-sdk-go](https://github.com/larksuite/oapi-sdk-go) | Feishu/Lark platform SDK |
| [slack-go/slack](https://github.com/slack-go/slack) | Slack integration |
| [bwmarrin/discordgo](https://github.com/bwmarrin/discordgo) | Discord integration |
| [go-telegram-bot-api](https://github.com/go-telegram-bot-api/telegram-bot-api) | Telegram integration |
| [line-bot-sdk-go](https://github.com/line/line-bot-sdk-go) | LINE integration |
| [dingtalk-stream-sdk-go](https://github.com/open-dingtalk/dingtalk-stream-sdk-go) | DingTalk stream integration |
| [google/uuid](https://github.com/google/uuid) | UUID generation |
| [stretchr/testify](https://github.com/stretchr/testify) | Testing assertions |
| [go-test/deep](https://github.com/go-test/deep) | Deep equality testing |

## Supported AI Agents (7)

- **Claude Code** (Anthropic) - Bidirectional stream-JSON protocol
- **Codex** (OpenAI) - npm-based
- **Cursor Agent** - Direct CLI invocation
- **Gemini CLI** (Google) - npm-based
- **Qoder CLI** - Code automation
- **OpenCode** - AI code generation
- **iFlow CLI** - Open-source AI agent

All agents communicate via PTY-based stream JSON protocol with permission prompting.

## Supported Messaging Platforms (9+)

| Platform | Protocol | Public IP Required |
|----------|----------|-------------------|
| Feishu/Lark | WebSocket + Stream API | No |
| DingTalk | Stream SDK | No |
| Slack | Socket Mode | No |
| Telegram | Long Polling | No |
| Discord | Gateway/WebSocket | No |
| QQ (OneBot) | WebSocket (NapCat) | No |
| QQ Bot (Official) | WebSocket Gateway | No |
| LINE | Webhook | Yes |
| WeChat Work | Webhook | Yes |

## Architecture

### Plugin-based Design

- **Platform interface**: `Name()`, `Start()`, `Reply()`, `Send()`, `Stop()`
- **Optional interfaces**: `TypingIndicator`, `MessageUpdater`, `SessionEnvInjector`, `ReplyContextReconstructor`
- Agent and platform implementations are registered via a plugin registry

### Key Features

- **Session management**: JSON persistence, multi-user multi-session, idle timeout
- **Streaming preview**: Real-time message updates on Telegram, Discord, Feishu
- **Speech-to-Text**: OpenAI Whisper, Groq, Qwen providers
- **Cron scheduling**: Natural language scheduling via robfig/cron
- **Bot relay**: Multi-bot cross-project message routing
- **Rate limiting**: Sliding window limiter (default 20 msg/60s)
- **i18n**: English and Chinese with auto-detection
- **Daemon mode**: systemd (Linux) and launchd (macOS) support

## Testing

- 19 test files covering core functionality
- `golangci-lint` for linting
- `testify` + `go-test/deep` for test assertions

## Project Structure

```
cc-connect/
├── cmd/cc-connect/    # CLI entry point
├── core/              # Main orchestration engine (~12K LOC)
├── agent/             # AI agent implementations (7 agents)
├── platform/          # Messaging platform adapters (9+ platforms)
├── daemon/            # Service management (systemd, launchd)
├── config/            # Configuration parsing
└── docs/              # Platform-specific documentation
```
