# S.A.M. - Smoke And Mirrors AI

SAM (Smoke And Mirrors) is a Discord bot that integrates Large Language Model capabilities through Ollama to provide conversational AI assistance. This page introduces SAM's purpose, core architecture, and key features.

**Related Pages:**
- Installation and configuration: [[Getting Started & Configuration]]
- Project directory structure: [[Project Structure]]
- LLM pipeline orchestration: [[Core Architecture & Message Pipeline]]
- Discord bot implementation: [[Discord Bot Initialization & Event Handling]]
- Tool system: [[Tools & External Integrations]]
- Memory system: [[Memory & Conversation History]]

**Sources:** [SAM/main.py:1-11](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/main.py#L1-L11), [README.md:1-24](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/README.md#L1-L24)

---

## What is SAM?

SAM (Smoke And Mirrors) is a conversational Discord bot powered by the `deepseek-r1-abliterated` language model running on a local Ollama server. The bot processes natural language messages, maintains conversation history, and can invoke specialized tools to provide weather information, process images, and generate text-to-speech responses.

**Message Triggers:**
- Direct messages (DMs)
- Messages that @mention the bot
- Replies to the bot's messages
- Messages containing the keyword "sam"

**Core Capabilities:**
- Natural language conversation with personality-driven responses
- Conversation history tracking (40 messages per channel)
- Weather search with location-aware forecasting
- Image attachment processing
- Text-to-speech generation
- Message logging to markdown files

**Sources:** [SAM/main.py:1-11](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/main.py#L1-L11), [SAM/discord_module/bot_factory.py:1-30](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L1-L30), [SAM/llm_module/llm_pipeline.py:1-50](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L1-L50), [README.md:11-14](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/README.md#L11-L14)

---

## Core Architecture

SAM's architecture consists of five primary subsystems that interact to process messages and generate responses:

**High-Level Module Architecture**

```mermaid
graph TB
    subgraph External["External Services"]
        Discord["Discord API"]
        Ollama["Ollama Server"]
    end
    
    subgraph SAM["SAM Application"]
        main["main.py"]
        
        subgraph DiscordMod["discord_module/"]
            bot_factory["bot_factory.py<br/>create_bot()"]
            events["events.py<br/>register_events()"]
            message_router["message_router.py<br/>route_message()"]
        end
        
        subgraph LLMMod["llm_module/"]
            llm_pipeline["llm_pipeline.py<br/>llm_chat()"]
            llm_generate["llm_generate.py<br/>llm_generate_chat_response()"]
            system_prompts["system_prompts.py"]
        end
        
        subgraph MemoryMod["memories/"]
            message_history["message_history.py<br/>channels_dict"]
            gather["gather_past_messages.py"]
        end
        
        subgraph ToolsMod["tools/"]
            weather["weather_search/"]
            voice["voice/"]
        end
        
        subgraph LogMod["message_logs/"]
            logger["message_logger.py<br/>log_message()"]
        end
    end
    
    Discord <--> events
    Ollama <--> llm_generate
    
    main --> bot_factory
    main --> llm_pipeline
    
    events --> message_router
    message_router --> llm_pipeline
    
    llm_pipeline --> message_history
    llm_pipeline --> llm_generate
    llm_pipeline --> ToolsMod
    llm_pipeline --> logger
    
    llm_generate --> system_prompts
```

**Module Responsibilities**

| Module | Key Components | Purpose |
|--------|----------------|---------|
| `discord_module/` | `bot_factory.py`, `events.py`, `message_router.py` | Discord bot initialization, event handling, message routing |
| `llm_module/` | `llm_pipeline.py`, `llm_generate.py`, `system_prompts.py` | LLM orchestration, prompt construction, response generation |
| `memories/` | `message_history.py`, `gather_past_messages.py` | Conversation history caching (in-memory `channels_dict`) |
| `tools/` | `weather_search/`, `voice/` | Weather forecasting, text-to-speech, image processing |
| `message_logs/` | `message_logger.py` | Interaction logging to markdown files |

**Sources:** [SAM/main.py:1-11](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/main.py#L1-L11), [SAM/discord_module/bot_factory.py:1-30](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L1-L30), [SAM/llm_module/llm_pipeline.py:1-150](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L1-L150)

---

## Application Startup

SAM initializes through a three-step process in `main.py`:

1. **LLM Initialization** ([SAM/main.py:6](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/main.py#L6)): `llm_create()` creates the Ollama model with embedded `personality_system_prompt`
2. **Bot Creation** ([SAM/main.py:8](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/main.py#L8)): `create_bot()` initializes the Discord bot, loads cogs, and registers event handlers
3. **Bot Connection** ([SAM/main.py:11](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/main.py#L11)): `bot.run()` connects to Discord using the token from `CONFIG.BOT.TOKEN`

**Startup Sequence**

```mermaid
sequenceDiagram
    participant main as "main.py"
    participant llm_create as "llm_create()"
    participant create_bot as "create_bot()"
    participant bot as "bot instance"
    
    main->>llm_create: "Initialize Ollama model"
    llm_create-->>main: "Model ready"
    
    main->>create_bot: "Create Discord bot"
    create_bot->>bot: "Load cogs (slash commands)"
    create_bot->>bot: "register_events()"
    create_bot-->>main: "Return bot instance"
    
    main->>bot: "set_bot(bot)"
    main->>bot: "bot.run(TOKEN)"
    bot-->>main: "Connected to Discord"
```

**Sources:** [SAM/main.py:1-11](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/main.py#L1-L11)

---

## Message Processing Flow

When a Discord message is received, it passes through a multi-stage pipeline:

**Message Flow Diagram**

```mermaid
flowchart LR
    Discord["Discord Message"] --> on_message["on_message()"]
    on_message --> should_ignore["should_ignore_message()"]
    
    should_ignore -->|Ignore| Discard["Discard"]
    should_ignore -->|Process| route_message["route_message()"]
    
    route_message -->|Triggered| llm_chat["llm_chat()"]
    route_message -->|Not Triggered| Discard
    
    llm_chat --> classify["classify_request()"]
    
    classify --> get_cache["get_channel_message_cache()"]
    get_cache --> llm_generate["llm_generate_chat_response()"]
    
    llm_generate --> send_response["_send_response()"]
    send_response --> post_process["_post_process()"]
    
    post_process --> log["log_message()"]
    post_process --> cache_update["Update channels_dict"]
```

**Key Processing Functions**

| Function | Module | Responsibility |
|----------|--------|----------------|
| `on_message()` | `discord_module/events.py` | Receives Discord message events |
| `should_ignore_message()` | `discord_functions/message_filters.py` | Filters unwanted messages (bot blacklist, empty content) |
| `route_message()` | `discord_functions/message_router.py` | Determines if message should trigger bot response |
| `llm_chat()` | `llm_module/llm_pipeline.py` | Main orchestration function coordinating response generation |
| `classify_request()` | `llm_module/llm_pipeline.py` | Classifies message type (attachment, weather, search, conversation) |
| `get_channel_message_cache()` | `memories/message_history.py` | Retrieves conversation history from `channels_dict` |
| `llm_generate_chat_response()` | `llm_module/llm_generate.py` | Calls Ollama to generate response |
| `_send_response()` | `llm_module/llm_pipeline.py` | Sends response to Discord, handles multipart messages |
| `_post_process()` | `llm_module/llm_pipeline.py` | Updates cache and logs interaction |
| `log_message()` | `message_logs/message_logger.py` | Writes interaction to markdown file |

For detailed message processing flows, see [[Core Architecture & Message Pipeline]].

**Sources:** [SAM/discord_module/events.py:1-50](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/events.py#L1-L50), [SAM/discord_functions/message_router.py:1-60](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/message_router.py#L1-L60), [SAM/llm_module/llm_pipeline.py:1-150](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L1-L150)

---

## Key Features

**Conversational AI:**
- LLM-powered responses using `deepseek-r1-abliterated` model
- Personality-driven behavior via embedded `personality_system_prompt`
- Conversation history tracking using `channels_dict` (40 messages per channel)

**Tool Integration:**
- Weather search via `weather_search/` (api.weather.gov integration)
- Text-to-speech via `voice/` (ElevenLabs API)
- Image processing via attachment handling

**Message Management:**
- In-memory message caching using `collections.deque`
- Discord history fetching via `gather_past_messages()`
- Interaction logging to markdown files in `message_logs/logs/`

**Discord Features:**
- Slash commands via `discord_module/cogs/`
- Message filtering via `should_ignore_message()`
- Multipart message handling for responses exceeding 2000 characters

For technology stack details and dependencies, see [[Getting Started & Configuration]].


**Sources:** [SAM/llm_module/system_prompts.py:1-50](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L1-L50), [SAM/memories/message_history.py:1-30](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memories/message_history.py#L1-L30), [SAM/tools/weather_search/weather_search.py:1-50](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_search.py#L1-L50)

---

## Design Patterns

**Architectural Patterns:**

| Pattern | Implementation | Purpose |
|---------|----------------|---------|
| **Modular Architecture** | `discord_module/`, `llm_module/`, `memories/`, `tools/` | Separation of concerns between subsystems |
| **Central Orchestrator** | `llm_chat()` in `llm_pipeline.py` | Single coordination point for message processing |
| **Asynchronous Processing** | `async`/`await` with `asyncio.to_thread()` | Non-blocking I/O for concurrent operations |
| **Circular Buffer Cache** | `deque(maxlen=40)` in `channels_dict` | Memory-efficient history tracking |
| **Two-Stage Tool Execution** | Tool detection model → Chat response model | Specialized models for different tasks |

**State Management:**
- **Message History:** In-memory `channels_dict` maps channel IDs to `deque` objects containing last 40 messages
- **Message Format:** Each message has `role` field (`user` or `assistant`) and `content`
- **Cache Lifecycle:** Populated on first message in channel via `gather_past_messages()`, cleared on bot restart
- **Persistence:** All interactions logged to markdown files via `log_message()`

For project structure details, see [[Project Structure]].


**Sources:** [SAM/llm_module/llm_pipeline.py:1-150](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L1-L150), [SAM/memories/message_history.py:1-80](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memories/message_history.py#L1-L80)

---

## Next Steps

This overview establishes the foundational understanding of SAM's architecture. For detailed implementation information:

- **Project organization and file structure**: [[Project Structure]]
- **Installation and configuration procedures**: [[Getting Started & Configuration]]
- **LLM implementation details**: [[Core Architecture & Message Pipeline]]
- **Message handling and routing logic**: [[Message Routing & Filtering]]
- **Tool integration patterns**: [[Tools & External Integrations]]
- **State management and logging**: [[Logging, Observability & Utilities]]

**Sources:** [SAM/main.py:1-10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/main.py#L1-L10), [SAM/SAM.py:1-149](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L1-L149)

---
