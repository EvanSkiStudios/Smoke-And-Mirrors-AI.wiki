# Project Structure

This page describes the directory layout and file organization of the SAM repository. It provides an overview of how the codebase is structured on disk, the purpose of each major directory, and how this physical structure maps to the logical subsystems described in the System Architecture ([[Home]]).

For information about how to set up dependencies and environment configuration, see Dependencies and Setup ([[Getting Started & Configuration]]).

---

## Repository Layout

The SAM repository follows a hierarchical structure with the main application code contained within the `SAM/` directory. The root level contains configuration files and the application entry point.

### Directory Tree

```mermaid
graph TB
    Root["Repository Root"]
    
    Root --> MainPy["main.py"]
    Root --> EnvRoot[".env"]
    Root --> GitIgnore[".gitignore"]
    
    Root --> SAMDir["SAM/"]
    
    SAMDir --> EnvSAM["SAM/.env"]
    SAMDir --> DiscordMod["discord_module/"]
    SAMDir --> LLMMod["llm_module/"]
    SAMDir --> MemMod["memory_module/"]
    SAMDir --> ToolsDir["tools/"]
    SAMDir --> MsgLogs["message_logs/"]
    SAMDir --> WebConsole["web_console/"]
    SAMDir --> DiscordFunc["discord_functions/"]
    SAMDir --> Images["images/"]
    
    DiscordMod --> Events["Event Handlers"]
    DiscordMod --> Router["Message Router"]
    DiscordMod --> BotInst["Bot Instance Manager"]
    
    LLMMod --> Pipeline["LLM Pipeline"]
    LLMMod --> Generate["LLM Generate"]
    LLMMod --> Prompts["System Prompts"]
    LLMMod --> Config["LLM Config"]
    
    MemMod --> History["Message History Cache"]
    MemMod --> Collect["Message Collector"]
    MemMod --> Process["Message Processor"]
    
    ToolsDir --> Weather["weather_search/"]
    ToolsDir --> Vision["vision/"]
    ToolsDir --> WebSearch["web_search/"]
    ToolsDir --> TTS["TTS"]
    
    Vision --> ImagesTemp["images_temp/"]
    
    MsgLogs --> Logs["logs/"]
    MsgLogs --> Refs["references/"]
    
    DiscordFunc --> Utility["utility/"]
    Utility --> AttachTemp["attachments_temp/"]
    
    style SAMDir fill:#e1f5ff
    style DiscordMod fill:#ffe1e1
    style LLMMod fill:#ffe1e1
    style MemMod fill:#e1ffe1
    style ToolsDir fill:#fff4e1
```

**Sources:** [.gitignore:1-45](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L1-L45)

---

## Root Level

The repository root contains the application entry point and top-level configuration files.

| File/Directory | Purpose |
|---------------|---------|
| `main.py` | Application entry point that initializes the bot instance, LLM client, and starts the Discord bot event loop |
| `.env` | Root-level environment configuration (typically Discord bot token and global settings) |
| `.gitignore` | Git ignore rules for environment files, cache directories, IDE files, and generated data |

The root `.env` file contains global configuration, primarily Discord-related settings loaded into `BOT_CONFIG`. This is separate from the SAM-specific configuration in `SAM/.env` to maintain a clear separation between external service credentials and application-specific LLM settings.

**Sources:** [.gitignore:1-6](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L1-L6)

---

## SAM/ Directory

The `SAM/` directory contains all application code and is organized into subsystem-specific subdirectories. This is the main application package.

### SAM/.env

Application-specific environment configuration file containing LLM model settings, API endpoints, and other SAM-specific parameters. These settings are loaded into `LLM_CONFIG` during initialization.

**Sources:** [.gitignore:5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L5)

### Configuration Hierarchy

```mermaid
graph LR
    RootEnv[".env<br/>(Root)"]
    SAMEnv["SAM/.env"]
    
    RootEnv --> BotConfig["BOT_CONFIG<br/>(Discord settings)"]
    SAMEnv --> LLMConfig["LLM_CONFIG<br/>(Model settings)"]
    
    BotConfig --> BotInit["create_bot()"]
    LLMConfig --> LLMInit["llm_create()"]
    
    BotInit --> MainPy["main.py"]
    LLMInit --> MainPy
    
    MainPy --> BotRun["Bot Execution"]
```

**Sources:** [.gitignore:4-5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L4-L5)

---

## discord_module/

Contains all Discord API integration code, including event handlers, message routing, and bot instance management.

### Key Components

| Component | Description |
|-----------|-------------|
| Event Handlers | `on_ready`, `on_connect`, `on_disconnect`, `on_message` events registered via `register_events()` |
| Message Router | `route_message()` function that determines whether to invoke LLM pipeline or process as command |
| Bot Instance Manager | `create_bot()` singleton pattern for bot initialization |
| Message Filters | `should_ignore_message()` and related filtering logic |
| Slash Commands | Discord cog implementations for `/tts`, `/cache`, etc. |

This module implements the interface between Discord and the core LLM pipeline, handling all Discord-specific concerns like message formatting, attachment downloading, and response delivery.

**Sources:** [.gitignore:22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L22)

---

## llm_module/

Contains LLM orchestration logic, prompt management, model configuration, and response generation.

### Key Components

| Component | File/Module | Description |
|-----------|-------------|-------------|
| Pipeline | `llm_chat()` | Central orchestration function coordinating message processing, LLM generation, and response delivery |
| Generation | `llm_generate_response()`, `llm_generate_chat_response()` | Functions interfacing with Ollama's chat API |
| System Prompts | `personality_system_prompt`, `chat_history_system_prompt` | Define SAM's identity and conversation processing rules |
| Configuration | `LLM_CONFIG` | Model selections (SAM model, tool model, vision model), context windows, temperatures |

The pipeline acts as the central control flow, invoking request classification, tool detection, memory retrieval, and final response generation. For detailed pipeline flow, see Core LLM Pipeline ([[Core Architecture & Message Pipeline]]).

**Sources:** [.gitignore:22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L22)

---

## memory_module/

Manages conversation context through in-memory caching and message collection from Discord history.

### Key Components

| Component | Description |
|-----------|-------------|
| `channels_dict` | Global dictionary mapping channel IDs to `deque` instances (circular buffers with `maxlen=40`) |
| `get_channel_message_cache()` | Entry point for retrieving cached message history for a channel |
| `gather_past_messages()` | Fetches message history from Discord API when cache is empty |
| `process_message()` | Normalizes message format (role assignment, TTS pattern removal, reply context) |

The memory system maintains a sliding window of the last 40 messages per channel in memory, providing conversational context to the LLM without requiring database persistence. See Memory System ([[Tools & External Integrations]]) for detailed behavior.

**Sources:** [.gitignore:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L13)

---

## tools/

Contains implementations of specialized capabilities that extend SAM's base chat functionality.

### Subdirectories

```mermaid
graph TB
    ToolsRoot["tools/"]
    
    ToolsRoot --> Weather["weather_search/"]
    ToolsRoot --> Vision["vision/"]
    ToolsRoot --> WebSearch["web_search/"]
    ToolsRoot --> TTSImpl["TTS Implementation"]
    
    Weather --> WeatherDetect["is_weather_request()"]
    Weather --> WeatherAPI["get_weather()"]
    Weather --> WeatherLLM["Weather LLM Pipeline"]
    
    Vision --> VisionImages["images_temp/"]
    Vision --> VisionModel["Qwen3-VL Integration"]
    Vision --> Digest["digest_attachments()"]
    
    WebSearch --> WebAPI["Google Search API<br/>(Currently Disabled)"]
    
    TTSImpl --> TTSDetect["message_is_tts()"]
    TTSImpl --> TTSSend["send_tts()"]
    TTSImpl --> ElevenLabs["ElevenLabs API"]
    
    style Weather fill:#fff4e1
    style Vision fill:#fff4e1
    style WebSearch fill:#fff4e1
```

**Sources:** [.gitignore:14, 28](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore:14, 28)

### weather_search/

Implements weather search functionality with three-stage processing: NLP-based request detection using spaCy, weather data fetching from api.weather.gov, and LLM-formatted response generation using the `__TOOL_DATA__` marker pattern. See Weather Search Tool ([[Weather Search Tool]]) for implementation details.

**Sources:** [.gitignore:14](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L14)

### vision/

Handles image analysis using the Qwen3-VL model. Contains `images_temp/` for temporary storage of downloaded Discord attachments during processing. Images are deleted after analysis via cleanup mechanisms in `digest_attachments()`. See Attachment Processing ([[Vision & Image Processing]]).

**Sources:** [.gitignore:28](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L28)

### web_search/

Web search tool implementation (currently marked as "outdated" and disabled in the codebase). Previously integrated with Google Search API for web queries.

**Sources:** [.gitignore:14](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L14)

---

## message_logs/

Stores persistent logs of all interactions in markdown format.

### Subdirectories

| Directory | Contents | Purpose |
|-----------|----------|---------|
| `logs/` | Timestamped markdown files | Complete conversation logs including user messages, thinking process, responses, history context, and full prompts |
| `references/` | Reference materials | Supporting documentation or reference data for log analysis |

The `log_message()` function writes to `logs/` after each interaction, providing a complete audit trail for debugging and analysis. Each log file is named with a timestamp and contains structured markdown sections.

**Sources:** [.gitignore:29-30](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L29-L30)

---

## discord_functions/

Contains utility functions supporting Discord-specific operations.

### Subdirectories

| Directory | Purpose |
|-----------|---------|
| `utility/` | General utility functions including attachment handling |
| `utility/attachments_temp/` | Temporary storage for downloaded Discord attachments during processing |

The `download_attachments()` function saves attachments to `attachments_temp/` before they are processed by `digest_attachments()` and passed to the LLM or vision model. Temporary files are cleaned up after processing.

**Sources:** [.gitignore:44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L44)

---

## web_console/

Contains the web-based interface for SAM, built with p5.js.

### Key Files

| File | Description |
|------|-------------|
| `p5.js` | p5.js library for web console rendering |
| `p5.sound.min.js` | p5.js sound extension |
| TextField component | Custom text input component for web console |

These library files are excluded from version control (listed in `.gitignore`) as they are third-party dependencies.

**Sources:** [.gitignore:36-43](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L36-L43)

---

## images/

General image storage directory for application assets (not temporary files). Contains images used by SAM or stored for reference.

**Sources:** [.gitignore:27](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L27)

---

## File-to-System Mapping

The following diagram maps the physical directory structure to the logical subsystems described in the System Architecture ([[Home]]).

```mermaid
graph TB
    subgraph PhysicalStructure["Physical Directory Structure"]
        MainFile["main.py"]
        
        DiscordDir["discord_module/"]
        LLMDir["llm_module/"]
        MemDir["memory_module/"]
        ToolsDir["tools/"]
        LogsDir["message_logs/"]
    end
    
    subgraph LogicalSubsystems["Logical Subsystems"]
        EntryPoint["Application Entry Point"]
        
        DiscordSys["Discord Module<br/>(Events, Routing, Bot Instance)"]
        LLMSys["LLM Module<br/>(Pipeline, Generation, Prompts)"]
        MemSys["Memory Module<br/>(Cache, Collector, Processor)"]
        ToolSys["Tools Subsystem<br/>(Weather, Vision, TTS, Search)"]
        LogSys["Logging System<br/>(Message Logger)"]
    end
    
    MainFile --> EntryPoint
    DiscordDir --> DiscordSys
    LLMDir --> LLMSys
    MemDir --> MemSys
    ToolsDir --> ToolSys
    LogsDir --> LogSys
    
    EntryPoint -.->|"Initializes"| DiscordSys
    EntryPoint -.->|"Initializes"| LLMSys
    
    DiscordSys -.->|"Invokes"| LLMSys
    LLMSys -.->|"Uses"| MemSys
    LLMSys -.->|"Uses"| ToolSys
    LLMSys -.->|"Uses"| LogSys
```

**Sources:** [.gitignore:1-45](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L1-L45)

---

## Python Cache and IDE Files

The repository excludes several categories of generated files from version control:

### Excluded Directories

| Pattern | Purpose |
|---------|---------|
| `__pycache__/` | Python bytecode cache directories at all levels |
| `.idea/` | JetBrains IDE configuration files |
| `shelf/`, `workspace.xml` | IDE-specific workspace state |

These are automatically generated by Python and IDEs and should not be committed. The `.gitignore` explicitly excludes cache directories for specific modules:
- `/SAM/__pycache__/`
- `/SAM/memories/__pycache__/`
- `/SAM/tools/weather_search/__pycache__`

**Sources:** [.gitignore:7-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L7-L25)

---

## Configuration Files Summary

SAM uses a two-tier configuration system:

| File | Scope | Typical Contents | Loaded Into |
|------|-------|------------------|-------------|
| `.env` (root) | Global/External | Discord bot token, admin user IDs | `BOT_CONFIG` |
| `SAM/.env` | Application | Model names, Ollama endpoint, context windows, temperatures | `LLM_CONFIG` |

This separation ensures that external service credentials (Discord) are kept distinct from application-specific AI configuration, improving security and maintainability.

**Sources:** [.gitignore:4-5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L4-L5)

---
