# Discord Bot Initialization & Event Handling

## Purpose and Scope

This document describes how the Discord bot is instantiated, configured, and managed throughout its operational lifecycle. It covers the initialization sequence from application entry to ready state, the cog loading mechanism, and the event-driven lifecycle management.

For details on how messages are processed after the bot is running, see [[Message Routing & Filtering]]. For command implementation details, see [[Discord Commands & Slash Commands]].

---

## Initialization Overview

The bot initialization follows a three-stage process: **creation**, **configuration**, and **execution**. The entry point is `main.py`, which orchestrates these stages in sequence.

**Initialization Sequence Diagram**

```mermaid
sequenceDiagram
    participant Main as main.py
    participant LLMCreate as llm_create()
    participant BotFactory as bot_factory.py
    participant MyBot as MyBot class
    participant SetupHook as setup_hook()
    participant Events as register_events()
    participant Discord as Discord API

    Main->>LLMCreate: llm_create()
    Note over LLMCreate: Initialize Ollama models<br/>(see [[Core Architecture & Message Pipeline]])
    
    Main->>BotFactory: create_bot()
    BotFactory->>MyBot: MyBot(command_prefix, intents, status)
    Note over MyBot: Extends commands.Bot
    
    BotFactory->>Events: register_events(bot)
    Events->>MyBot: Register event handlers:<br/>on_ready, on_connect,<br/>on_disconnect, on_message
    
    BotFactory-->>Main: return bot instance
    
    Main->>MyBot: bot.run(CONFIG.BOT.TOKEN)
    MyBot->>MyBot: setup_hook()
    
    loop For each cog
        SetupHook->>MyBot: load_extension(cog)
    end
    
    SetupHook->>MyBot: tree.sync()
    Note over SetupHook: Sync slash commands globally
    
    MyBot->>Discord: Connect with token
    Discord-->>MyBot: on_connect event
    Discord-->>MyBot: on_ready event
    Note over MyBot: Bot is now operational
```

**Sources:** [SAM/main.py:1-9](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/main.py#L1-L9), [SAM/discord_module/bot_factory.py:43-51](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L43-L51), [SAM/discord_module/events.py:16-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L16-L32)

---

## Application Entry Point

The `main.py` file serves as the application entry point and executes three critical operations in sequence:

| Line | Operation | Purpose |
|------|-----------|---------|
| 3-5 | `llm_create()` | Initialize Ollama LLM models before bot starts |
| 7 | `create_bot()` | Instantiate and configure the Discord bot |
| 8 | `get_config()` | Load environment configuration |
| 9 | `bot.run(CONFIG.BOT.TOKEN)` | Start the bot's event loop |

The initialization order is intentional: LLM models must be available before the bot begins processing messages.

**Sources:** [SAM/main.py:1-9](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/main.py#L1-L9)

---

## Bot Factory and Creation

The `create_bot()` function in `bot_factory.py` instantiates the bot with specific configuration and returns a fully configured instance ready for execution.

### Discord Intents Configuration

Intents define which events Discord will send to the bot:

```python
intents = discord.Intents.default()
intents.message_content = True      # Required to read message content
intents.emojis_and_stickers = True  # Required for emoji/sticker handling
```

**Sources:** [SAM/discord_module/bot_factory.py:8-10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L8-L10)

### MyBot Instance Creation

The `create_bot()` function instantiates the `MyBot` class with three parameters:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `command_prefix` | `["$s "]` | Trigger prefix for traditional commands |
| `intents` | See above | Specifies event permissions |
| `status` | `discord.Status.online` | Initial presence status |

**Sources:** [SAM/discord_module/bot_factory.py:43-48](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L43-L48)

---

## MyBot Class and Setup Hook

The `MyBot` class extends `discord.ext.commands.Bot` and overrides the `setup_hook()` method to perform asynchronous initialization tasks.

**MyBot Class Structure**

```mermaid
classDiagram
    class Bot {
        <<discord.ext.commands>>
    }
    
    class MyBot {
        +setup_hook() async
    }
    
    class Cogs {
        <<Extensions>>
        bot_commands
        slash_commands.analyze
        slash_commands.delete
        slash_commands.help
        slash_commands.neuralize
        slash_commands.parrot
        slash_commands.search
        slash_commands.status
        slash_commands.tts
        slash_commands.weather
    }
    
    class CommandTree {
        +sync() async
        +copy_global_to()
    }
    
    Bot <|-- MyBot
    MyBot --> Cogs : loads via setup_hook()
    MyBot --> CommandTree : syncs commands
```

**Sources:** [SAM/discord_module/bot_factory.py:16-41](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L16-L41)

### Setup Hook Execution

The `setup_hook()` method is called automatically by discord.py during bot initialization, before the `on_ready` event. It performs two critical tasks:

1. **Cog Loading** - Asynchronously loads all extension modules
2. **Command Synchronization** - Registers slash commands with Discord's API

**Cog Loading Process:**

```mermaid
flowchart TD
    SetupHook["setup_hook() invoked"]
    CogList["Define cogs list<br/>(9 extension modules)"]
    LoadLoop["For each cog in list"]
    LoadExt["await self.load_extension(cog)"]
    SyncGlobal["await self.tree.sync()"]
    Complete["Setup complete"]
    
    SetupHook --> CogList
    CogList --> LoadLoop
    LoadLoop --> LoadExt
    LoadExt --> LoadLoop
    LoadLoop --> SyncGlobal
    SyncGlobal --> Complete
```

**Sources:** [SAM/discord_module/bot_factory.py:17-40](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L17-L40)

### Loaded Cogs

The following cogs are loaded during `setup_hook()`:

| Cog Module | Purpose |
|------------|---------|
| `discord_functions.cogs.bot_commands` | Traditional prefix commands (ping, test) |
| `discord_functions.cogs.slash_commands.analyze` | Message analysis command |
| `discord_functions.cogs.slash_commands.delete` | Message deletion command |
| `discord_functions.cogs.slash_commands.help` | Help documentation command |
| `discord_functions.cogs.slash_commands.neuralize` | Cache clearing command |
| `discord_functions.cogs.slash_commands.parrot` | Message repetition command |
| `discord_functions.cogs.slash_commands.search` | Web search command |
| `discord_functions.cogs.slash_commands.status` | Bot status management command |
| `discord_functions.cogs.slash_commands.tts` | Text-to-speech command |
| `discord_functions.cogs.slash_commands.weather` | Weather query command |

**Sources:** [SAM/discord_module/bot_factory.py:19-30](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L19-L30)

### Command Synchronization

After loading all cogs, `setup_hook()` synchronizes slash commands with Discord:

- **Line 40:** `await self.tree.sync()` - Performs global command synchronization
- **Lines 35-37 (commented):** Alternative guild-specific sync for faster testing

Global synchronization takes time to propagate across Discord's infrastructure but ensures commands are available in all guilds where the bot is installed.

**Sources:** [SAM/discord_module/bot_factory.py:34-40](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L34-L40)

---

## Event Registration

The `register_events()` function in `events.py` decorates the bot instance with event handlers. This function is called from `create_bot()` before the bot instance is returned.

**Event Registration Flow**

```mermaid
flowchart LR
    CreateBot["create_bot()"]
    InstantiateMyBot["MyBot instance created"]
    RegisterEvents["register_events(bot)"]
    DecorateHandlers["Decorate bot with<br/>event handlers"]
    ReturnBot["Return configured bot"]
    
    CreateBot --> InstantiateMyBot
    InstantiateMyBot --> RegisterEvents
    RegisterEvents --> DecorateHandlers
    DecorateHandlers --> ReturnBot
    
    subgraph "Event Handlers"
        OnReady["@bot.event<br/>on_ready()"]
        OnConnect["@bot.event<br/>on_connect()"]
        OnDisconnect["@bot.event<br/>on_disconnect()"]
        OnMessage["@bot.event<br/>on_message()"]
    end
    
    DecorateHandlers -.-> OnReady
    DecorateHandlers -.-> OnConnect
    DecorateHandlers -.-> OnDisconnect
    DecorateHandlers -.-> OnMessage
```

**Sources:** [SAM/discord_module/bot_factory.py:50](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L50), [SAM/discord_module/events.py:16-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L16-L32)

### Asyncio Lock

A module-level `asyncio.Lock()` is created at line 13 to prevent concurrent message processing:

```python
lock = asyncio.Lock()
```

This lock is acquired in the `on_message` handler, ensuring messages are processed sequentially even when multiple messages arrive simultaneously.

**Sources:** [SAM/discord_module/events.py:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L13)

---

## Lifecycle Events

The bot responds to four lifecycle events, each serving a distinct purpose in operational management:

**Lifecycle State Machine**

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    
    Disconnected --> Connecting : bot.run() called
    Connecting --> Connected : on_connect event
    Connected --> Ready : on_ready event
    
    Ready --> Disconnected : on_disconnect event
    Connected --> Disconnected : Connection lost
    
    Disconnected --> Connecting : Reconnection attempt
    
    note right of Ready
        Bot is fully operational
        Can process messages
    end note
    
    note right of Disconnected
        Logged via logger.error()
    end note
    
    note right of Connected
        Logged via logger.info()
    end note
```

**Sources:** [SAM/discord_module/events.py:16-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L16-L32)

### on_connect Event

Fired when the bot successfully establishes a connection to Discord's gateway:

- **Trigger:** TCP connection established
- **Action:** Logs connection event with bot username
- **Log Level:** INFO

**Sources:** [SAM/discord_module/events.py:26-27](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L26-L27)

### on_ready Event

Fired when the bot has completed internal setup and is ready to receive events:

- **Trigger:** After authentication and initial guild sync
- **Action:** Logs ready state with bot username
- **Log Level:** INFO
- **Note:** This is when the bot becomes fully operational

**Sources:** [SAM/discord_module/events.py:18-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L18-L19)

### on_disconnect Event

Fired when the bot loses connection to Discord:

- **Trigger:** Connection loss or intentional disconnection
- **Action:** Logs disconnection event with bot username
- **Log Level:** ERROR
- **Note:** Bot will automatically attempt to reconnect

**Sources:** [SAM/discord_module/events.py:22-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L22-L23)

### on_message Event

Fired for every message the bot can see (based on intents):

- **Trigger:** Message created in accessible channel
- **Action:** Routes message to processing pipeline via `route_message()`
- **Concurrency:** Protected by `asyncio.Lock()` to ensure sequential processing

```python
@bot.event
async def on_message(message):
    async with lock:
        await route_message(bot, message)
```

This event is the entry point to the entire message processing pipeline documented in [[Historical Message Collection & Processing]].

**Sources:** [SAM/discord_module/events.py:29-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L29-L32)

---

## Logger Configuration

All events use a shared logger instance configured via `setup_logger(__name__)`:

- **Module:** `utility_scripts.system_logging`
- **Logger Name:** Module name (`discord_module.events`)
- **Usage:** Provides operational visibility into bot lifecycle

**Sources:** [SAM/discord_module/events.py:8-9](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L8-L9)

---

## Complete Initialization Flow

**End-to-End Initialization with Code Entities**

```mermaid
flowchart TD
    Start["Application Start"]
    
    MainPy["main.py entry point"]
    LLMCreate["llm_create()<br/><i>from llm_module.llm_create</i>"]
    
    CreateBotFunc["create_bot()<br/><i>from bot_factory.py</i>"]
    
    ConfigIntents["Configure intents<br/>message_content=True<br/>emojis_and_stickers=True"]
    
    InstantiateMyBot["MyBot(<br/>  command_prefix=['$s '],<br/>  intents=intents,<br/>  status=discord.Status.online<br/>)"]
    
    RegisterEventsFunc["register_events(bot)<br/><i>from events.py</i>"]
    
    ReturnBot["Return bot instance"]
    
    GetConfig["CONFIG = get_config()"]
    
    BotRun["bot.run(CONFIG.BOT.TOKEN)"]
    
    SetupHook["MyBot.setup_hook() invoked"]
    
    LoadCogs["Load 9 cogs via<br/>self.load_extension()"]
    
    SyncCommands["self.tree.sync()<br/>Register slash commands"]
    
    ConnectDiscord["Connect to Discord gateway"]
    
    OnConnect["on_connect() event<br/>logger.info()"]
    
    OnReady["on_ready() event<br/>logger.info()"]
    
    OperationalState["Bot Operational<br/>on_message() handles messages"]
    
    Start --> MainPy
    MainPy --> LLMCreate
    LLMCreate --> CreateBotFunc
    
    CreateBotFunc --> ConfigIntents
    ConfigIntents --> InstantiateMyBot
    InstantiateMyBot --> RegisterEventsFunc
    RegisterEventsFunc --> ReturnBot
    
    ReturnBot --> GetConfig
    GetConfig --> BotRun
    
    BotRun --> SetupHook
    SetupHook --> LoadCogs
    LoadCogs --> SyncCommands
    SyncCommands --> ConnectDiscord
    
    ConnectDiscord --> OnConnect
    OnConnect --> OnReady
    OnReady --> OperationalState
```

**Sources:** [SAM/main.py:1-9](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/main.py#L1-L9), [SAM/discord_module/bot_factory.py:8-51](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L8-L51), [SAM/discord_module/events.py:16-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L16-L32)

---

## Key Design Decisions

### Asynchronous Setup Hook

The `setup_hook()` method is `async`, allowing cogs to be loaded concurrently if needed. The `load_extension()` calls are awaited sequentially in the current implementation.

**Sources:** [SAM/discord_module/bot_factory.py:17-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L17-L32)

### Event Registration Pattern

Event handlers are registered via a separate `register_events()` function rather than being defined directly in the `MyBot` class. This separation allows the event logic to be maintained independently from the bot factory.

**Sources:** [SAM/discord_module/events.py:16-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L16-L32), [SAM/discord_module/bot_factory.py:50](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L50)

### Message Processing Lock

The `asyncio.Lock()` in `on_message` ensures that even if Discord sends multiple message events simultaneously, they are processed one at a time. This prevents race conditions in the message cache and LLM interaction.

**Sources:** [SAM/discord_module/events.py:13, 31-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py:13, 31-32)

### Global Command Sync

The bot uses global command synchronization (`tree.sync()`) rather than guild-specific sync. This means slash commands take longer to appear (up to 1 hour) but work in all guilds where the bot is installed.

**Sources:** [SAM/discord_module/bot_factory.py:40](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L40)

---

## Related Systems

- **Message Processing Pipeline** ([[Historical Message Collection & Processing]]) - Details how `on_message` routes and processes incoming messages
- **Command System** ([[Discord Commands & Slash Commands]]) - Documents the cogs loaded during `setup_hook()`
- **Configuration** ([[Getting Started & Configuration]]) - Explains the `CONFIG` namespace and environment variables
- **LLM Creation** ([[Core Architecture & Message Pipeline]]) - Describes what `llm_create()` initializes before bot startup

---

---

## Purpose and Scope

This document describes the Discord event handling system in SAM, specifically the `register_events` mechanism and the individual event handlers that respond to Discord platform events. Event handling serves as the entry point for all Discord-initiated interactions with the bot, including message receipt, connection status changes, and lifecycle events.

For information about bot initialization and how `register_events` is invoked during startup, see the Bot Initialization section above. For information about how messages are routed after the `on_message` event fires, see [[Message Routing & Filtering]].

## Event Registration System

The event registration system is implemented in [SAM/discord_module/events.py:16-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L16-L32) through the `register_events` function, which accepts a Discord bot instance and decorates it with event handlers.

### Registration Function Structure

```mermaid
graph TB
    BotInstance["bot instance<br/>(discord.Client)"]
    RegisterFunc["register_events(bot)"]
    
    RegisterFunc --> OnReady["@bot.event<br/>on_ready()"]
    RegisterFunc --> OnDisconnect["@bot.event<br/>on_disconnect()"]
    RegisterFunc --> OnConnect["@bot.event<br/>on_connect()"]
    RegisterFunc --> OnMessage["@bot.event<br/>on_message(message)"]
    
    BotInstance --> RegisterFunc
    
    OnReady --> Logger["logger.info()"]
    OnDisconnect --> Logger
    OnConnect --> Logger
    OnMessage --> AsyncLock["async with lock"]
    AsyncLock --> RouteMessage["route_message(bot, message)"]
```

**Diagram: Event Registration Architecture**

The `register_events` function uses Discord.py's decorator pattern to bind event handlers to the bot instance. Each handler is decorated with `@bot.event` and follows Discord.py's event naming conventions (e.g., `on_ready`, `on_message`).

**Sources:** [SAM/discord_module/events.py:16-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L16-L32)

## Event Handlers

SAM implements four core Discord event handlers, each serving a specific lifecycle or operational purpose.

### Event Handler Summary

| Event Handler | Trigger Condition | Primary Action | Logging Level |
|---------------|-------------------|----------------|---------------|
| `on_ready` | Bot successfully logs into Discord and is ready to receive events | Log bot username | INFO |
| `on_connect` | Bot establishes connection to Discord gateway | Log connection status | INFO |
| `on_disconnect` | Bot loses connection to Discord gateway | Log disconnection status | ERROR |
| `on_message` | Any message is created in a channel the bot can see | Route message through processing pipeline | N/A (delegated) |

**Sources:** [SAM/discord_module/events.py:18-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L18-L32)

### on_ready Handler

The `on_ready` event handler [SAM/discord_module/events.py:18-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L18-L19) fires when the bot has successfully authenticated and is ready to process events. This event may fire multiple times during a bot's lifecycle (e.g., after reconnections), not just at initial startup.

```python
@bot.event
async def on_ready():
    logger.info(f'We have logged in as {bot.user}')
```

The handler logs the bot's username using the INFO severity level, providing confirmation that the bot is operational.

**Sources:** [SAM/discord_module/events.py:18-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L18-L19)

### on_connect and on_disconnect Handlers

The connection lifecycle handlers monitor the bot's network connection state to Discord's gateway:

- **`on_connect`** [SAM/discord_module/events.py:26-27](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L26-L27) fires when the bot establishes a connection to Discord's gateway, logging at INFO level
- **`on_disconnect`** [SAM/discord_module/events.py:22-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L22-L23) fires when the bot loses its connection, logging at ERROR level to indicate a problematic state

These handlers provide observability into network stability and help diagnose connection-related issues.

**Sources:** [SAM/discord_module/events.py:22-27](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L22-L27)

### on_message Handler

The `on_message` handler [SAM/discord_module/events.py:30-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L30-L32) serves as the primary entry point for all message processing in SAM. This handler receives every message created in channels accessible to the bot, including messages from other bots and the bot itself.

```mermaid
sequenceDiagram
    participant Discord as "Discord Platform"
    participant EventHandler as "on_message handler"
    participant Lock as "asyncio.Lock"
    participant Router as "route_message"
    
    Discord->>EventHandler: "message created event"
    EventHandler->>Lock: "async with lock"
    Lock->>Lock: "acquire lock"
    Lock->>Router: "route_message(bot, message)"
    Router-->>Router: "process message"
    Router-->>Lock: "complete"
    Lock->>Lock: "release lock"
    Lock-->>EventHandler: "return"
```

**Diagram: on_message Event Processing Flow**

The handler implements two critical behaviors:

1. **Concurrency Control**: Wraps message routing in an `asyncio.Lock` context manager to ensure sequential processing
2. **Routing Delegation**: Forwards the message to `route_message` from the message routing module

**Sources:** [SAM/discord_module/events.py:30-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L30-L32)

## Message Processing Concurrency

The event handler module declares a module-level `asyncio.Lock` instance [SAM/discord_module/events.py:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L13) used exclusively by the `on_message` handler:

```python
lock = asyncio.Lock()
```

### Lock Acquisition Strategy

The `on_message` handler acquires this lock using the `async with` context manager pattern [SAM/discord_module/events.py:31-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L31-L32):

```python
@bot.event
async def on_message(message):
    async with lock:
        await route_message(bot, message)
```

This ensures that only one message is processed at a time, preventing race conditions in the message routing and LLM pipeline systems. While this serializes message processing and eliminates parallelism, it provides the following guarantees:

- **Message Order Preservation**: Messages are processed in the order they are received by the event handler
- **State Consistency**: Shared state (e.g., message history cache) is not corrupted by concurrent modifications
- **Resource Management**: Only one LLM generation or external API call occurs at a time

### Concurrency Implications

**Diagram: Concurrency Control via asyncio.Lock**

```mermaid
graph TD
    M1["Message 1<br/>arrives"] --> Lock1["lock.acquire()"]
    Lock1 --> Process1["route_message(bot, msg1)"]
    Process1 --> Release1["lock.release()"]
    
    M2["Message 2<br/>arrives"] --> Wait2["waits for lock"]
    Release1 --> Lock2["lock.acquire()"]
    Wait2 --> Lock2
    Lock2 --> Process2["route_message(bot, msg2)"]
    Process2 --> Release2["lock.release()"]
    
    M3["Message 3<br/>arrives"] --> Wait3["waits for lock"]
    Release2 --> Lock3["lock.acquire()"]
    Wait3 --> Lock3
    Lock3 --> Process3["route_message(bot, msg3)"]
```

The lock serializes message processing, ensuring message N+1 only begins after message N completes the entire pipeline (routing, LLM generation, response sending, post-processing). This design prioritizes correctness over throughput.

### Performance Characteristics

The sequential processing model has the following characteristics:

| Aspect | Behavior |
|--------|----------|
| **Throughput** | One message at a time; subsequent messages wait |
| **Latency** | First message: minimal overhead; queued messages: additive wait time |
| **Cache Safety** | No race conditions on `channels_dict` or message history |
| **LLM Concurrency** | Single LLM request at a time to Ollama service |
| **Memory Usage** | Constant (no parallel state duplication) |

**Sources:** [SAM/discord_module/events.py:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L13), [SAM/discord_module/events.py:31-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L31-L32)

## Code Entity Reference

**Diagram: Event Handling Code Entity Map**

```mermaid
graph TB
    subgraph EventsModule["SAM/discord_module/events.py"]
        LoggerSetup["logger = setup_logger(__name__)<br/>line 9"]
        LockDecl["lock = asyncio.Lock()<br/>line 13"]
        
        RegisterFunc["register_events(bot)<br/>line 16"]
        
        RegisterFunc --> OnReadyFunc["on_ready()<br/>line 18-19"]
        RegisterFunc --> OnConnectFunc["on_connect()<br/>line 26-27"]
        RegisterFunc --> OnDisconnectFunc["on_disconnect()<br/>line 22-23"]
        RegisterFunc --> OnMessageFunc["on_message(message)<br/>line 30-32"]
        
        OnReadyFunc --> LogInfo1["logger.info(bot.user)"]
        OnConnectFunc --> LogInfo2["logger.info(connected)"]
        OnDisconnectFunc --> LogError["logger.error(disconnected)"]
        
        OnMessageFunc --> LockContext["async with lock"]
        LockContext --> RouteCall["route_message(bot, message)"]
    end
    
    subgraph ExternalDeps["External Dependencies"]
        RouterModule["discord_module.message_router<br/>route_message()"]
        LoggingModule["utility_scripts.system_logging<br/>setup_logger()"]
    end
    
    RouteCall -.-> RouterModule
    LoggerSetup -.-> LoggingModule
```

This diagram maps the concrete code entities in the event handling system:

| Entity Type | Code Symbol | Location | Purpose |
|-------------|-------------|----------|---------|
| **Module Variable** | `logger` | Line 9 | Logger instance for event handler output |
| **Module Variable** | `lock` | Line 13 | asyncio.Lock for serializing message processing |
| **Function** | `register_events(bot)` | Line 16 | Decorates bot instance with event handlers |
| **Event Handler** | `on_ready()` | Lines 18-19 | Logs when bot is ready |
| **Event Handler** | `on_connect()` | Lines 26-27 | Logs gateway connection |
| **Event Handler** | `on_disconnect()` | Lines 22-23 | Logs gateway disconnection |
| **Event Handler** | `on_message(message)` | Lines 30-32 | Routes messages with concurrency control |
| **External Function** | `route_message()` | discord_module.message_router | Message routing logic (see [[Message Routing & Filtering]]) |
| **External Function** | `setup_logger()` | utility_scripts.system_logging | Logger initialization (see [[Utility Scripts & Rate Limiting]]) |

**Sources:** [SAM/discord_module/events.py:1-33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L1-L33)

## Integration with Bot Lifecycle

The `register_events` function is invoked during bot initialization (see the Bot Initialization section above), binding these event handlers to the bot instance before the bot connects to Discord. Once registered, the handlers persist for the bot's entire lifecycle, responding to events asynchronously as Discord dispatches them.

After the `on_message` handler receives a message, it delegates to the message routing system (see [[Message Routing & Filtering]]), which applies filtering logic and determines whether to invoke the LLM pipeline.

**Sources:** [SAM/discord_module/events.py:16-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L16-L32)

---
