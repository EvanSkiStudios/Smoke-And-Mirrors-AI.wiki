# Getting Started & Configuration

## Purpose and Scope

This document covers the installation requirements, external service dependencies, environment configuration, and initial setup procedures needed to deploy and run the Smoke-And-Mirrors-AI bot. This includes Python package dependencies, API credentials, Ollama LLM configuration, and directory structure requirements.

For information about the overall project architecture and subsystems, see [[Home]]. For details on how the bot is initialized and started, see [[Discord Bot Initialization & Event Handling]].

---

## Python Package Dependencies

The system requires twelve Python packages, each serving specific functional roles. The complete dependency specification is defined in [SAM/requirements.txt:1-12](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/requirements.txt#L1-L12).

### Core Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `discord` | ~2.3.2 | Discord API client library for bot functionality |
| `python-dotenv` | ~1.2.1 | Environment variable management from `.env` files |
| `ollama` | ~0.6.0 | Python client for Ollama LLM API integration |
| `requests` | ~2.32.4 | HTTP client for external API calls (weather, search) |

### Utility and Processing

| Package | Version | Purpose |
|---------|---------|---------|
| `emoji` | ~2.14.1 | Emoji parsing and handling for Discord messages |
| `regex` | ~2024.11.6 | Advanced pattern matching for request classification |
| `numpy` | ~2.2.6 | Numerical operations for emotion vector calculations |
| `ijson` | ~3.4.0 | Streaming JSON parser for large response handling |

### External Service Integration

| Package | Version | Purpose |
|---------|---------|---------|
| `elevenlabs` | ~2.15.0 | Text-to-speech API client for audio generation |
| `Flask` | ~3.1.2 | Web server framework for future web console |

### Development Tools

| Package | Version | Purpose |
|---------|---------|---------|
| `pytest` | ~8.4.2 | Testing framework for unit tests |

**Note**: The legacy package `dotenv` (~0.9.9) is also listed but is superseded by `python-dotenv`.

**Sources**: [SAM/requirements.txt:1-12](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/requirements.txt#L1-L12)

---

## Dependency Resolution Graph

```mermaid
graph TB
    subgraph "Discord Integration Layer"
        discord["discord ~2.3.2"]
        emoji["emoji ~2.14.1"]
    end
    
    subgraph "LLM Integration Layer"
        ollama["ollama ~0.6.0"]
        requests["requests ~2.32.4"]
        ijson["ijson ~3.4.0"]
    end
    
    subgraph "Tool Integration Layer"
        regex["regex ~2024.11.6"]
        numpy["numpy ~2.2.6"]
        elevenlabs["elevenlabs ~2.15.0"]
    end
    
    subgraph "Infrastructure Layer"
        dotenv["python-dotenv ~1.2.1"]
        flask["Flask ~3.1.2"]
        pytest["pytest ~8.4.2"]
    end
    
    App["Smoke-And-Mirrors-AI Application"]
    
    App --> discord
    App --> emoji
    App --> ollama
    App --> requests
    App --> regex
    App --> numpy
    App --> elevenlabs
    App --> dotenv
    
    discord --> requests
    ollama --> requests
    elevenlabs --> requests
    
    flask -.->|"Future Use"| App
    pytest -.->|"Development Only"| App
    
    style App fill:#e1f5ff,stroke:#333,stroke-width:3px
```

**Sources**: [SAM/requirements.txt:1-12](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/requirements.txt#L1-L12)

---

## Environment Variable Configuration

The system reads configuration from `.env` files using the `python-dotenv` package. Configuration is loaded in [SAM/discord_module/config.py:5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/config.py#L5) and converted into a `SimpleNamespace` object for dot-notation access.

### Required Environment Variables

#### Discord Bot Credentials

| Variable | Type | Purpose | Example |
|----------|------|---------|---------|
| `TOKEN` | string | Discord bot authentication token | `MTIzNDU2Nzg5MDEyMzQ1Njc4OQ.GhIjKl...` |
| `APPLICATION_ID` | string | Discord application ID | `1234567890123456789` |

#### Server and Channel Configuration

| Variable | Type | Purpose | Example |
|----------|------|---------|---------|
| `GMCD_SERVER_ID` | string | Primary Discord server (guild) ID | `987654321098765432` |
| `GMCD_CHANNEL_ID` | string | Primary channel ID for bot operation | `876543210987654321` |
| `TEST_SERVER_ID` | string | Test server ID for development | `765432109876543210` |
| `DM_CHANNEL_ID` | string | Direct message channel ID (if applicable) | `654321098765432109` |

#### User Access Control

| Variable | Type | Purpose | Example |
|----------|------|---------|---------|
| `MASTER_USER_ID` | string | Administrator user ID with elevated privileges | `123456789012345678` |

#### External Service APIs

| Variable | Type | Purpose | Required For |
|----------|------|---------|--------------|
| `ELEVENLABS_API_KEY` | string | ElevenLabs API key for TTS | Text-to-speech functionality |
| `GOOGLE_SEARCH_API_KEY` | string | Google Custom Search API key | Web search tool |
| `GOOGLE_SEARCH_ENGINE_ID` | string | Google Custom Search engine ID | Web search tool |

### Configuration Loading Flow

```mermaid
flowchart LR
    subgraph "Environment Files"
        EnvFile[".env file<br/>Key=Value pairs"]
    end
    
    subgraph "Configuration Module"
        LoadDotenv["load_dotenv()"]
        OsGetenv["os.getenv()"]
        ConfigDict["config_dict<br/>Nested dictionary"]
        NSConverter["ns() function<br/>Recursive converter"]
        CONFIG["CONFIG<br/>SimpleNamespace object"]
    end
    
    subgraph "Application Access"
        GetConfig["get_config()"]
        BotFactory["bot_factory.py"]
        SAMCore["SAM core modules"]
        Tools["Tool modules"]
    end
    
    EnvFile -->|"reads"| LoadDotenv
    LoadDotenv --> OsGetenv
    OsGetenv -->|"BOT.TOKEN"| ConfigDict
    OsGetenv -->|"SERVERS.GMCD_SERVER_ID"| ConfigDict
    OsGetenv -->|"MASTER_USER_ID"| ConfigDict
    
    ConfigDict --> NSConverter
    NSConverter --> CONFIG
    
    CONFIG --> GetConfig
    GetConfig --> BotFactory
    GetConfig --> SAMCore
    GetConfig --> Tools
    
    style CONFIG fill:#fff4e1,stroke:#333,stroke-width:2px
```

The configuration system provides hierarchical access via dot notation, for example: `CONFIG.BOT.TOKEN` accesses the bot token, and `CONFIG.SERVERS.GMCD_SERVER_ID` accesses the primary server ID.

**Sources**: [SAM/discord_module/config.py:1-33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/config.py#L1-L33), [SAM/~OBSOLETE/discord_bot.py:40-56](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L40-L56)

---

## External Service Requirements

### Ollama LLM Server

**Required**: Yes (critical dependency)

Ollama must be installed and running locally or accessible via network. The system uses multiple models:

- **Primary Chat Model**: `deepseek-r1-abliterated` - Used for conversational responses and tool result synthesis
- **Tool Calling Model**: `llama3.2-abliterate` - Used for structured tool invocation in weather and web search pipelines

**Installation**:
```bash
# Install Ollama (varies by platform)
# Visit https://ollama.ai for platform-specific instructions

# Pull required models
ollama pull deepseek-r1-abliterated
ollama pull llama3.2-abliterate
```

**Default Connection**: `http://localhost:11434`

### ElevenLabs TTS API

**Required**: No (optional feature)

Text-to-speech functionality requires an ElevenLabs API account and key. Set `ELEVENLABS_API_KEY` in `.env` to enable.

### Google Custom Search API

**Required**: No (optional tool)

Web search functionality requires both `GOOGLE_SEARCH_API_KEY` and `GOOGLE_SEARCH_ENGINE_ID`. Without these, the web search tool will be unavailable.

### National Weather Service API

**Required**: No (optional tool)

Weather search uses the public National Weather Service API, which does not require authentication. However, it only provides weather data for US locations.

**Sources**: High-level architecture diagrams, [SAM/requirements.txt:4](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/requirements.txt#L4)

---

## Discord Bot Setup

### Bot Creation and Permissions

1. **Create Discord Application**:
   - Visit https://discord.com/developers/applications
   - Create new application
   - Navigate to "Bot" section
   - Create bot user
   - Copy bot token to `TOKEN` environment variable
   - Copy application ID to `APPLICATION_ID` environment variable

2. **Required Bot Permissions**:
   - Read Messages/View Channels
   - Send Messages
   - Send Messages in Threads
   - Embed Links
   - Attach Files
   - Read Message History
   - Add Reactions
   - Use Slash Commands

3. **Required Intents**:
   - Message Content Intent (enabled in [SAM/discord_module/bot_factory.py:9](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L9))
   - Emojis and Stickers Intent (enabled in [SAM/discord_module/bot_factory.py:10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L10))

4. **OAuth2 URL Generation**:
   ```
   https://discord.com/api/oauth2/authorize?client_id=YOUR_APPLICATION_ID&permissions=412317240384&scope=bot%20applications.commands
   ```

**Sources**: [SAM/discord_module/bot_factory.py:8-10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L8-L10)

---

## Directory Structure Requirements

The application expects the following directory structure for proper operation:

```
SAM/
├── attachments_temp/       # Temporary storage for downloaded Discord attachments
├── images_temp/            # Temporary storage for image processing
├── images/                 # Persistent image storage
├── logs/                   # Message log files (*.md format)
├── references/             # Reference materials and documentation
├── discord_module/         # Discord integration modules
├── tools/                  # Tool implementations (weather, search)
│   └── web_search/
│       └── search_determinator/
│           └── search_patterns.json
├── message_logs/           # Message logging system
├── memory_module/          # Conversation memory and caching
└── utility_scripts/        # Shared utility functions
```

**Temporary directories** (`attachments_temp/`, `images_temp/`) are gitignored and should be created before first run. These are automatically cleaned after processing.

**Log directory** (`logs/`) stores markdown-formatted conversation logs with timestamps.

**Configuration files** like `search_patterns.json` must exist with valid JSON content for pattern-matching functionality.

**Sources**: Repository file structure, [SAM/tools/web_search/search_determinator/search_patterns.json:1-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/web_search/search_determinator/search_patterns.json#L1-L13)

---

## Installation and Configuration Steps

### 1. Clone Repository

```bash
git clone https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI.git
cd Smoke-And-Mirrors-AI/SAM
```

### 2. Install Python Dependencies

```bash
pip install -r requirements.txt
```

**Note**: Python 3.10+ recommended based on type hint usage and async features.

### 3. Create Required Directories

```bash
mkdir -p attachments_temp images_temp logs references images
```

### 4. Configure Environment Variables

Create `.env` file in the `SAM/` directory:

```env
# Discord Bot Configuration
TOKEN=your_discord_bot_token
APPLICATION_ID=your_application_id

# Server Configuration
GMCD_SERVER_ID=your_primary_server_id
GMCD_CHANNEL_ID=your_primary_channel_id
TEST_SERVER_ID=your_test_server_id
DM_CHANNEL_ID=your_dm_channel_id

# Access Control
MASTER_USER_ID=your_user_id

# Optional: External Services
ELEVENLABS_API_KEY=your_elevenlabs_key
GOOGLE_SEARCH_API_KEY=your_google_api_key
GOOGLE_SEARCH_ENGINE_ID=your_search_engine_id
```

### 5. Install and Configure Ollama

```bash
# Install Ollama (platform-specific)
# See https://ollama.ai

# Pull required models
ollama pull deepseek-r1-abliterated
ollama pull llama3.2-abliterate

# Verify installation
ollama list
```

### 6. Verify Configuration

Create a simple verification script or use Python REPL:

```python
from discord_module.config import get_config

config = get_config()
print(f"Bot Token: {'✓' if config.BOT.TOKEN else '✗'}")
print(f"Application ID: {'✓' if config.BOT.APPLICATION_ID else '✗'}")
print(f"Server ID: {'✓' if config.SERVERS.GMCD_SERVER_ID else '✗'}")
```

### 7. Run Initial Test

```bash
python main.py
```

The bot should:
- Connect to Discord successfully
- Log "We have logged in as [BotName]"
- Load all command cogs
- Sync slash commands (may take time to propagate)

**Sources**: [SAM/requirements.txt:1-12](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/requirements.txt#L1-L12), [SAM/discord_module/config.py:1-33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/config.py#L1-L33), [SAM/discord_module/bot_factory.py:16-51](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L16-L51)

---

## Configuration Object Structure

The `CONFIG` SimpleNamespace provides hierarchical access to all configuration values loaded from environment variables:

```mermaid
classDiagram
    class CONFIG {
        +BOT: SimpleNamespace
        +SERVERS: SimpleNamespace
        +MASTER_USER_ID: string
    }
    
    class BOT {
        +TOKEN: string
        +APPLICATION_ID: string
    }
    
    class SERVERS {
        +GMCD_SERVER_ID: string
        +GMCD_CHANNEL_ID: string
        +TEST_SERVER_ID: string
        +DM_CHANNEL_ID: string
    }
    
    CONFIG *-- BOT
    CONFIG *-- SERVERS
    
    class get_config {
        <<function>>
        +returns: CONFIG
    }
    
    class ns {
        <<function>>
        +dict d
        +returns: SimpleNamespace
    }
    
    get_config --> CONFIG
    ns ..> CONFIG : creates
```

The `ns()` function at [SAM/discord_module/config.py:8-11](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/config.py#L8-L11) recursively converts nested dictionaries into `SimpleNamespace` objects, enabling dot-notation access patterns like:

- `CONFIG.BOT.TOKEN`
- `CONFIG.SERVERS.GMCD_SERVER_ID`
- `CONFIG.MASTER_USER_ID`

This configuration object is imported throughout the codebase via `from discord_module.config import get_config`.

**Sources**: [SAM/discord_module/config.py:8-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/config.py#L8-L32)

---

## Cog Loading System

The bot uses Discord.py's cog system to modularize commands. All cogs are loaded during the bot's `setup_hook()` lifecycle method:

```mermaid
flowchart TB
    subgraph "Bot Initialization"
        MainPy["main.py<br/>Entry Point"]
        CreateBot["create_bot()<br/>Factory Function"]
        MyBot["MyBot<br/>commands.Bot subclass"]
    end
    
    subgraph "Cog Loading - setup_hook()"
        SetupHook["async setup_hook()"]
        CogList["cogs list<br/>Module path strings"]
        LoadExtension["await self.load_extension()"]
    end
    
    subgraph "Command Cogs"
        BotCommands["discord_functions.cogs.bot_commands"]
        Analyze["slash_commands.analyze"]
        Delete["slash_commands.delete"]
        Help["slash_commands.help"]
        Neuralize["slash_commands.neuralize"]
        Parrot["slash_commands.parrot"]
        Search["slash_commands.search"]
        Status["slash_commands.status"]
        TTS["slash_commands.tts"]
        Weather["slash_commands.weather"]
    end
    
    subgraph "Finalization"
        TreeSync["self.tree.sync()"]
        Discord["Discord API"]
    end
    
    MainPy --> CreateBot
    CreateBot --> MyBot
    MyBot -->|"triggers"| SetupHook
    
    SetupHook --> CogList
    CogList --> LoadExtension
    
    LoadExtension --> BotCommands
    LoadExtension --> Analyze
    LoadExtension --> Delete
    LoadExtension --> Help
    LoadExtension --> Neuralize
    LoadExtension --> Parrot
    LoadExtension --> Search
    LoadExtension --> Status
    LoadExtension --> TTS
    LoadExtension --> Weather
    
    SetupHook --> TreeSync
    TreeSync -->|"registers commands"| Discord
```

The cog paths are defined in [SAM/discord_module/bot_factory.py:19-30](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L19-L30). After all cogs are loaded, `self.tree.sync()` at [SAM/discord_module/bot_factory.py:40](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L40) registers all slash commands globally with Discord's API.

**Note**: Global command sync can take up to 1 hour to propagate. For faster testing, guild-specific sync can be used (commented code at [SAM/discord_module/bot_factory.py:34-37](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L34-L37)).

**Sources**: [SAM/discord_module/bot_factory.py:16-41](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L16-L41)

---

## Testing Setup

The repository includes a pytest-based testing infrastructure for validating request classification logic.

### Running Tests

```bash
# From SAM/ directory
pytest

# Run specific test file
pytest tools/web_search/search_determinator/unit\ tests/test_search_classifier.py

# Run with verbose output
pytest -v
```

### Test Structure

The test system validates pattern matching for web search classification using parametrized test cases defined in [SAM/tools/web_search/search_determinator/unit tests/test_search_classifier.py:22-68](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/web_search/search_determinator/unit tests/test_search_classifier.py#L22-L68).

The tests load patterns from [SAM/tools/web_search/search_determinator/search_patterns.json:1-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/web_search/search_determinator/search_patterns.json#L1-L13) and verify that:
- Direct search commands are correctly identified
- Polite/indirect phrasings are recognized
- Question-style requests match patterns
- Non-search messages are properly excluded
- Bot name prefix variations work correctly

**Sources**: [SAM/tools/web_search/search_determinator/unit tests/test_search_classifier.py:1-69](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/web_search/search_determinator/unit tests/test_search_classifier.py#L1-L69), [SAM/requirements.txt:11](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/requirements.txt#L11)

---

## Common Setup Issues

### Issue: Bot Connects But Doesn't Respond

**Causes**:
- Message Content Intent not enabled in Discord Developer Portal
- Bot lacks required channel permissions
- Ollama not running or models not pulled

**Solutions**:
1. Enable Message Content Intent at https://discord.com/developers/applications
2. Verify bot has "Read Message History" and "Send Messages" permissions
3. Run `ollama list` to confirm models are available

### Issue: Slash Commands Not Appearing

**Causes**:
- Commands not yet propagated (global sync takes time)
- Application ID mismatch
- Bot not invited with `applications.commands` scope

**Solutions**:
1. Wait up to 1 hour for global command sync
2. Verify `APPLICATION_ID` matches Discord application
3. Re-invite bot with correct OAuth2 URL including `applications.commands` scope

### Issue: Tool Calls Fail

**Causes**:
- Missing API credentials in `.env`
- Invalid API keys
- Network connectivity issues

**Solutions**:
1. Verify all required environment variables are set
2. Test API keys independently
3. Check Ollama server is accessible

**Sources**: [SAM/discord_module/bot_factory.py:8-10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/bot_factory.py#L8-L10), [SAM/discord_module/config.py:1-33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/config.py#L1-L33)

---
