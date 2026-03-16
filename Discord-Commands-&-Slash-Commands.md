# Discord Commands & Slash Commands

This document provides technical documentation for Discord slash commands implemented in SAM (Smoke And Mirrors AI). Slash commands use Discord's application command interface and are invoked using the `/` prefix in Discord chat.

## Command Overview

SAM implements slash commands as separate Discord Cogs, each registered with the bot during initialization. Commands use the `discord.app_commands` framework for modern Discord API integration.

| Command | Description | Access Level | Primary File |
|---------|-------------|--------------|--------------|
| `/tts` | Generate text-to-speech audio using ElevenLabs API | All Users | [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py) |
| `/cache` | Populate message history cache with N past messages from current channel | Admin Only | [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py) |

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py), [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py)
</old_str>

<old_str>
### Command Execution Flow

```mermaid
flowchart TD
    User["User invokes<br/>/command in Discord"]
    DiscordAPI["Discord API"]
    
    subgraph "Bot Processing"
        Interaction["interaction object<br/>(user, channel, parameters)"]
        CogHandler["Cog command method"]
        
        PermCheck{Admin-only<br/>command?}
        MasterCheck{"interaction.user.id ==<br/>CONFIG.MASTER_USER_ID"}
        
        Defer["interaction.response.defer()<br/>(for long operations)"]
        BusinessLogic["Execute command logic"]
        Response["interaction.response.send_message<br/>or interaction.followup.send"]
    end
    
    subgraph "External Operations"
        TTSGenerate["text_to_speech()<br/>ElevenLabs API"]
        CacheGather["get_channel_message_cache()<br/>Discord History API"]
    end
    
    User --> DiscordAPI
    DiscordAPI --> Interaction
    Interaction --> CogHandler
    
    CogHandler --> PermCheck
    PermCheck -->|"Yes (/cache)"| MasterCheck
    PermCheck -->|"No (/tts)"| Defer
    
    MasterCheck -->|"Authorized"| Defer
    MasterCheck -->|"Denied"| Response
    
    Defer --> BusinessLogic
    
    BusinessLogic --> TTSGenerate
    BusinessLogic --> CacheGather
    
    TTSGenerate --> Response
    CacheGather --> Response
    
    Response --> DiscordAPI
    DiscordAPI --> User
```

All slash commands receive an `interaction` object from Discord containing the invoking user, channel context, and command parameters. The `/cache` command performs admin authorization by checking `interaction.user.id` against `CONFIG.MASTER_USER_ID` loaded from environment variables.

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:20-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L20-L36), [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:35-45](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L35-L45)
</old_str>
<new_str>
## Slash Command Architecture

### Cog Registration Pattern

```mermaid
graph TB
    subgraph "Bot Initialization"
        BotInit["Bot Instance<br/>(Discord Client)"]
        SetupHook["setup_hook"]
    end
    
    subgraph "Slash Command Cogs"
        TTSCog["TTS<br/>commands.Cog"]
        CacheCog["Cache<br/>commands.Cog"]
    end
    
    subgraph "Command Handlers"
        TTSHandler["@app_commands.command<br/>name='tts'<br/>async def tts(interaction, text: str)"]
        CacheHandler["@app_commands.command<br/>name='cache'<br/>async def Cache(interaction, amount: int)"]
    end
    
    subgraph "External Services"
        ElevenLabs["text_to_speech<br/>(tools/text_to_speech/elevenlabs_voice.py)"]
        MemoryCache["get_channel_message_cache<br/>(memory_module/message_history.py)"]
    end
    
    subgraph "Configuration"
        TTSLogger["setup_logger<br/>(__name__)"]
        CacheConfig["CONFIG.MASTER_USER_ID<br/>(from .env)"]
    end
    
    BotInit --> SetupHook
    SetupHook -->|"add_cog(TTS(bot))"| TTSCog
    SetupHook -->|"add_cog(Cache(bot))"| CacheCog
    
    TTSCog --> TTSHandler
    CacheCog --> CacheHandler
    
    TTSHandler --> ElevenLabs
    TTSHandler --> TTSLogger
    
    CacheHandler --> MemoryCache
    CacheHandler --> CacheConfig
    CacheHandler --> TTSLogger
```

Each slash command is implemented as a `commands.Cog` subclass. The Cog contains a command handler method decorated with `@app_commands.command` that defines the command name, description, and parameters. An async `setup` function registers the Cog with the bot instance during initialization.

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:15-40](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L15-L40), [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:30-49](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L30-L49)

---

## Command Execution Flow

**Discord Slash Command Interaction Flow**

```mermaid
flowchart TD
    User["User invokes<br/>/command in Discord"]
    DiscordAPI["Discord API"]
    
    subgraph BotProcessing["Bot Processing"]
        Interaction["interaction object<br/>(user, channel, parameters)"]
        CogHandler["Cog command method"]
        
        PermCheck{"Admin-only<br/>command?"}
        MasterCheck{"interaction.user.id ==<br/>int(CONFIG.MASTER_USER_ID)"}
        
        Defer["interaction.response.defer()<br/>(for long operations)"]
        BusinessLogic["Execute command logic"]
        Response["interaction.response.send_message<br/>or interaction.followup.send"]
    end
    
    subgraph ExternalOps["External Operations"]
        TTSGenerate["text_to_speech()<br/>ElevenLabs API"]
        CacheGather["get_channel_message_cache()<br/>Discord History API"]
    end
    
    User --> DiscordAPI
    DiscordAPI --> Interaction
    Interaction --> CogHandler
    
    CogHandler --> PermCheck
    PermCheck -->|"Yes (/cache)"| MasterCheck
    PermCheck -->|"No (/tts)"| Defer
    
    MasterCheck -->|"Authorized"| Defer
    MasterCheck -->|"Denied"| Response
    
    Defer --> BusinessLogic
    
    BusinessLogic --> TTSGenerate
    BusinessLogic --> CacheGather
    
    TTSGenerate --> Response
    CacheGather --> Response
    
    Response --> DiscordAPI
    DiscordAPI --> User
```

All slash commands receive an `interaction` object from Discord containing the invoking user, channel context, and command parameters. The `/cache` command performs admin authorization by checking `interaction.user.id` against `CONFIG.MASTER_USER_ID` loaded from environment variables.

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:20-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L20-L36), [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:35-45](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L35-L45)

## `/tts` Command

### Overview

The `/tts` command generates text-to-speech audio from user-provided text using the ElevenLabs API. The command accepts a text parameter, converts it to speech, and sends the resulting audio file as a Discord attachment.

### Command Signature

```
/tts text:<text>
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `text` | `str` | Yes | Text content to convert to speech |

### Implementation

The `TTS` Cog class [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:15-18](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L15-L18) inherits from `commands.Cog` and initializes with a reference to the Discord client. The command handler is defined at [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:19-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L19-L36).

### Execution Flow

```mermaid
flowchart TD
    Invoke["User invokes /tts text='Hello world'"]
    Logger["logger.debug()<br/>Log command invocation"]
    Defer["interaction.response.defer()<br/>Prevent timeout"]
    
    TTS["text_to_speech(text, file_name=text)<br/>ElevenLabs API call"]
    
    Check{tts_file<br/>exists?}
    
    Random{"random.randint(1, 100) == 45<br/>1% Easter egg chance"}
    
    EasterEgg["Send YouTube link<br/>Colt 45 commercial"]
    ErrorMsg["Send error message<br/>'Probably out of cash'"]
    
    Success["interaction.followup.send<br/>discord.File(tts_file)"]
    Cleanup["os.remove(tts_file)<br/>Delete temp file"]
    
    Invoke --> Logger
    Logger --> Defer
    Defer --> TTS
    TTS --> Check
    
    Check -->|"No (error)"| Random
    Random -->|"Yes"| EasterEgg
    Random -->|"No"| ErrorMsg
    
    Check -->|"Yes"| Success
    Success --> Cleanup
```

### Detailed Behavior

1. **Logging**: The command invocation is logged at DEBUG level [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:21](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L21) with the user and text content.

2. **Response Deferral**: `await interaction.response.defer()` [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L22) is called immediately to prevent the 3-second Discord timeout during API processing.

3. **TTS Generation**: The `text_to_speech` function [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:24](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L24) is called with the text and filename. This function interfaces with the ElevenLabs API (see [[Text-to-Speech (ElevenLabs)]] for TTS implementation details).

4. **Error Handling**: If `tts_file` is falsy [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L25), the command logs an error and sends a failure message. There is a 1% chance [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:29](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L29) to send a YouTube link instead of the standard error message.

5. **File Transmission**: On success, `discord.File(tts_file)` [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L35) sends the audio file via `interaction.followup.send`.

6. **Cleanup**: The temporary file is deleted using `os.remove(tts_file)` [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L36).

### Example Usage

```
/tts text:This is a test message for text to speech conversion
```

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:1-41](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L1-L41)

## `/cache` Command

### Overview

The `/cache` command populates the message history cache with N past messages from the current channel. This is an **admin-only** command restricted to the user specified by `MASTER_USER_ID` in environment configuration.

### Command Signature

```
/cache amount:<amount>
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `amount` | `int` | Yes | Number of past messages to cache from channel history |

### Implementation

The `Cache` Cog class [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:30-33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L30-L33) inherits from `commands.Cog`. Configuration is loaded from `.env` via `load_dotenv()` [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:16](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L16) and converted to a `SimpleNamespace` object [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:19-27](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L19-L27) for dot-notation access.

### Authorization Flow

```mermaid
flowchart TD
    Invoke["User invokes /cache amount=50"]
    Logger["logger.debug()<br/>Log command and amount"]
    
    AuthCheck{"interaction.user.id ==<br/>int(CONFIG.MASTER_USER_ID)"}
    
    Denied["interaction.response.send_message<br/>'This is an Admin only command'<br/>delete_after=6"]
    
    Execute["get_channel_message_cache(<br/>  client,<br/>  interaction,<br/>  amount=amount<br/>)"]
    
    Success["interaction.response.send_message<br/>'cache complete'<br/>delete_after=6"]
    
    Invoke --> Logger
    Logger --> AuthCheck
    
    AuthCheck -->|"No"| Denied
    AuthCheck -->|"Yes"| Execute
    
    Execute --> Success
```

### Detailed Behavior

1. **Logging**: Command invocation is logged [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L36) with the user and requested amount.

2. **Authorization**: The command checks if `interaction.user.id` matches `CONFIG.MASTER_USER_ID` [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:38](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L38). Non-admin users receive a denial message that auto-deletes after 6 seconds [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:39-40](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L39-L40).

3. **Cache Population**: On authorized execution, `get_channel_message_cache` [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:43](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L43) is called with the Discord client, interaction object, and the requested amount. This function is documented in detail in [[In-Memory Channel Cache]].

4. **Confirmation**: A success message is sent [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:45](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L45) and auto-deleted after 6 seconds.

### Configuration Structure

The `CONFIG` object is constructed using the `ns()` helper function [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:19-21](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L19-L21), which recursively converts dictionaries to `SimpleNamespace` objects:

```python
config_dict = {
    "MASTER_USER_ID": os.getenv("MASTER_USER_ID"),
}
CONFIG = ns(config_dict)
```

This pattern enables access via `CONFIG.MASTER_USER_ID` instead of dictionary syntax.

### Example Usage

Admin user caching 100 messages:
```
/cache amount:100
```

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:1-50](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L1-L50)

---

## `/tts` Command

### Overview

The `/tts` command generates text-to-speech audio from user-provided text using the ElevenLabs API. The command accepts a text parameter, converts it to speech, and sends the resulting audio file as a Discord attachment.

### Command Signature

```
/tts text:<text>
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `text` | `str` | Yes | Text content to convert to speech |

### Implementation

The `TTS` Cog class [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:15-17](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L15-L17) inherits from `commands.Cog` and initializes with a reference to the Discord client. The command handler is defined at [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:19-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L19-L36).

### Execution Flow

**TTS Command Processing Pipeline**

```mermaid
flowchart TD
    Invoke["User invokes /tts text='Hello world'"]
    Logger["logger.debug()<br/>Log command invocation"]
    Defer["interaction.response.defer()<br/>Prevent timeout"]
    
    TTS["text_to_speech(text, file_name=text)<br/>ElevenLabs API call"]
    
    Check{"tts_file<br/>exists?"}
    
    Random{"random.randint(1, 100) == 45<br/>1% Easter egg chance"}
    
    EasterEgg["Send YouTube link<br/>Colt 45 commercial"]
    ErrorMsg["Send error message<br/>'Probably out of cash'"]
    
    Success["interaction.followup.send<br/>discord.File(tts_file)"]
    Cleanup["os.remove(tts_file)<br/>Delete temp file"]
    
    Invoke --> Logger
    Logger --> Defer
    Defer --> TTS
    TTS --> Check
    
    Check -->|"No (error)"| Random
    Random -->|"Yes"| EasterEgg
    Random -->|"No"| ErrorMsg
    
    Check -->|"Yes"| Success
    Success --> Cleanup
```

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:19-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L19-L36)

### Detailed Behavior

1. **Logging**: The command invocation is logged at DEBUG level [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:21](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L21) with the user and text content.

2. **Response Deferral**: `await interaction.response.defer()` [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L22) is called immediately to prevent the 3-second Discord timeout during API processing.

3. **TTS Generation**: The `text_to_speech` function [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:24](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L24) is called with the text and filename. This function interfaces with the ElevenLabs API (see [[Text-to-Speech (ElevenLabs)]] for TTS implementation details).

4. **Error Handling**: If `tts_file` is falsy [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:25-26](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L25-L26), the command logs an error and sends a failure message. There is a 1% chance [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:29](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L29) to send a YouTube link instead of the standard error message.

5. **File Transmission**: On success, `discord.File(tts_file)` [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L35) sends the audio file via `interaction.followup.send`.

6. **Cleanup**: The temporary file is deleted using `os.remove(tts_file)` [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L36).

### Example Usage

```
/tts text:This is a test message for text to speech conversion
```

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:1-41](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L1-L41)

---

## Common Patterns and Implementation Details

### Cog Registration Pattern

All slash command modules follow this registration pattern [discord_functions/cogs/slash_commands/analyze.py:66-67](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/discord_functions/cogs/slash_commands/analyze.py#L66-L67):

```python
async def setup(bot: commands.Bot):
    await bot.add_cog(CommandCog(bot))
```

This async function is called during bot initialization in `setup_hook`.

### Logging Infrastructure

Every command module initializes logging via `setup_logger(__name__)` [discord_functions/cogs/slash_commands/analyze.py:10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/discord_functions/cogs/slash_commands/analyze.py#L10), which provides consistent log formatting across commands.

### Configuration Access

Commands requiring admin authentication load environment variables and convert to `SimpleNamespace` [discord_functions/cogs/slash_commands/delete.py:17-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/discord_functions/cogs/slash_commands/delete.py#L17-L25):

```python
config_dict = {
    "MASTER_USER_ID": os.getenv("MASTER_USER_ID"),
}
CONFIG = ns(config_dict)
```

The `ns` helper function [discord_functions/cogs/slash_commands/delete.py:17-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/discord_functions/cogs/slash_commands/delete.py#L17-L19) enables dot-notation access: `CONFIG.MASTER_USER_ID`.

### Response Timing

Commands use `delete_after` parameter for ephemeral responses:
- `/analyze`: 6 seconds [discord_functions/cogs/slash_commands/analyze.py:63](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/discord_functions/cogs/slash_commands/analyze.py#L63)
- `/delete`: 6 seconds [discord_functions/cogs/slash_commands/delete.py:69](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/discord_functions/cogs/slash_commands/delete.py#L69)
- `/neuralize`: 5 seconds [discord_functions/cogs/slash_commands/neuralize.py:42](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/discord_functions/cogs/slash_commands/neuralize.py#L42)

**Sources:** [discord_functions/cogs/slash_commands/analyze.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/discord_functions/cogs/slash_commands/analyze.py), [discord_functions/cogs/slash_commands/delete.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/discord_functions/cogs/slash_commands/delete.py), [discord_functions/cogs/slash_commands/neuralize.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/discord_functions/cogs/slash_commands/neuralize.py)

---

## Permission Model Summary

| Command | Permission Check | Enforcement Location |
|---------|------------------|---------------------|
| `/analyze` | None | N/A |
| `/delete` | `MASTER_USER_ID` | [delete.py:36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/delete.py#L36) |
| `/help` | None | N/A |
| `/neuralize` | `MASTER_USER_ID` | [neuralize.py:36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/neuralize.py#L36) |
| `/status` | None | N/A |
| `/tts` | None | N/A |

Admin commands validate permissions before executing business logic and return early if unauthorized.

**Sources:** [discord_functions/cogs/slash_commands/delete.py:36-39](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/discord_functions/cogs/slash_commands/delete.py#L36-L39), [discord_functions/cogs/slash_commands/neuralize.py:36-37](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/discord_functions/cogs/slash_commands/neuralize.py#L36-L37)

---
