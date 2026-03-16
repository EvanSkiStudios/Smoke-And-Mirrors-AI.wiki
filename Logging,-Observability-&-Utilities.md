# Logging, Observability & Utilities

This document covers the supporting utilities and infrastructure components that provide essential services across the SAM system. These include general-purpose utility functions for data processing, a standardized logging infrastructure for observability, and a web console interface for monitoring.

For information about the LLM pipeline and core message processing, see [[Core Architecture & Message Pipeline]]. For memory and message logging, see [[Tools & External Integrations]].

---

## Utility Functions

SAM provides a collection of general-purpose utility functions in `utility_scripts/utility.py` that are used throughout the codebase for common data processing tasks.

### MIME Type Parsing

The `parse_mime_type` function [SAM/utility_scripts/utility.py:18-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L18-L35) parses MIME type strings into structured components. It returns a `MimeType` named tuple containing:

- `media_type`: Top-level type (e.g., 'text', 'image')
- `media_subtype`: Subtype (e.g., 'plain', 'webp')
- `params`: MIME parameters as a dictionary (e.g., `{'charset': 'utf-8'}`)

The parser handles parameter extraction by splitting on semicolons and equals signs, building a dictionary of key-value pairs for any MIME parameters present in the input string.

### Response Splitting

The `split_response` function [SAM/utility_scripts/utility.py:38-53](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L38-L53) splits long text responses into chunks that comply with Discord's 2000-character message limit. The algorithm:

1. Returns the response as-is if under `max_len` (default 2000)
2. For longer responses, searches backward for the last space or newline within `max_len`
3. Splits at that boundary to avoid breaking mid-word
4. Strips leading/trailing whitespace from chunks
5. Continues until the entire response is chunked

This ensures multi-part Discord messages maintain readability without truncating words.

### Date and Time

The `current_date_time` function [SAM/utility_scripts/utility.py:57-62](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L57-L62) returns a formatted string with the current date and time in natural language. It formats the date as "Month Day, Year" and time as "HH:MM AM/PM", returning a complete sentence like:

```
The current date is January 15, 2024. The current time is 03:45 PM.
```

This is typically used in system prompts to provide temporal context to the LLM.

**Diagram: Utility Function Usage Across SAM**

```mermaid
graph TB
    subgraph "utility_scripts/utility.py"
        parse_mime_type["parse_mime_type()<br/>Returns MimeType"]
        split_response["split_response()<br/>max_len=2000"]
        current_date_time["current_date_time()<br/>Returns formatted string"]
        MimeType["MimeType<br/>NamedTuple"]
    end
    
    subgraph "Consumers"
        AttachmentProcessing["Attachment Processing<br/>tools/"]
        DiscordSending["Discord Response Sending<br/>LLM Pipeline"]
        SystemPrompts["System Prompt Building<br/>LLM Module"]
    end
    
    parse_mime_type --> MimeType
    MimeType --> AttachmentProcessing
    split_response --> DiscordSending
    current_date_time --> SystemPrompts
    
    AttachmentProcessing -.->|"digest_attachments<br/>categorizes files"| parse_mime_type
    DiscordSending -.->|"_send_response<br/>splits long messages"| split_response
    SystemPrompts -.->|"build_system_prompt<br/>adds temporal context"| current_date_time
```

**Sources:** [SAM/utility_scripts/utility.py:1-63](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L1-L63)

---

## Logging Infrastructure

SAM implements a centralized logging system in `utility_scripts/system_logging.py` that provides color-coded console output and standardized formatting across all modules.

### ColorFormatter Class

The `ColorFormatter` class [SAM/utility_scripts/system_logging.py:5-18](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L5-L18) extends Python's `logging.Formatter` to add ANSI color codes based on log level. It defines the following color mappings:

| Log Level | Color | ANSI Code |
|-----------|-------|-----------|
| DEBUG | Cyan | `\033[36m` |
| INFO | Bright White | `\033[97m` |
| WARNING | Yellow | `\033[33m` |
| ERROR | Red | `\033[31m` |
| CRITICAL | Red Background | `\033[41m` |

The `format` method wraps each log message with the appropriate color code and a reset sequence `\033[0m`, ensuring terminal output is visually distinguishable by severity.

### Logger Setup

The `setup_logger` function [SAM/utility_scripts/system_logging.py:21-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/36m` |
| INFO | Bright White | `\033[97m` |
| WARNING | Yellow | `\033[33m` |
| ERROR | Red | `\033[31m` |
| CRITICAL | Red Background | `\033[41m` |

The `format` method wraps each log message with the appropriate color code and a reset sequence `\033[0m`, ensuring terminal output is visually distinguishable by severity.

### Logger Setup

The `setup_logger` function [SAM/utility_scripts/system_logging.py:21-35) creates or retrieves a logger with consistent configuration. It:

1. Creates a `StreamHandler` writing to `sys.stdout`
2. Attaches a `ColorFormatter` with the format: `"%(asctime)s [%(levelname)s] %(message)s"`
3. Sets the logger level (default: `logging.DEBUG`)
4. Prevents duplicate handlers by checking if handlers already exist
5. Disables propagation to avoid duplicate messages from parent loggers

This function is called at the top of every module that requires logging, accepting a `name` parameter (typically `__name__`) to identify the logging source.

### Logger Usage Pattern

All major SAM modules follow this pattern:

```python
from utility_scripts.system_logging import setup_logger

logger = setup_logger(__name__)

# Usage examples:
logger.debug("Debug information")
logger.info("Informational message")
logger.warning("Warning condition")
logger.error("Error occurred")
logger.critical("Critical failure")
```

**Diagram: Logging Infrastructure Architecture**

```mermaid
graph TB
    subgraph "utility_scripts/system_logging.py"
        setup_logger["setup_logger(name, level)<br/>Factory Function"]
        ColorFormatter["ColorFormatter<br/>extends logging.Formatter"]
        COLORS["COLORS Dictionary<br/>levelno → ANSI code"]
        format_method["format(record)<br/>Wraps with colors"]
    end
    
    subgraph "Logger Components"
        StreamHandler["StreamHandler<br/>sys.stdout"]
        LoggerInstance["Logger Instance<br/>logger.debug/info/etc"]
        FormatString["Format String<br/>'%(asctime)s [%(levelname)s] %(message)s'"]
    end
    
    subgraph "Consuming Modules"
        LLMPipeline["LLM Pipeline<br/>llm_module/"]
        DiscordModule["Discord Module<br/>discord_module/"]
        MemoryModule["Memory Module<br/>memory_module/"]
        ToolsModule["Tools Module<br/>tools/"]
        SlashCommands["Slash Commands<br/>cogs/"]
    end
    
    setup_logger --> StreamHandler
    setup_logger --> ColorFormatter
    setup_logger --> LoggerInstance
    
    ColorFormatter --> COLORS
    ColorFormatter --> format_method
    ColorFormatter --> FormatString
    
    StreamHandler --> ColorFormatter
    
    LLMPipeline -.->|"logger = setup_logger(__name__)"| setup_logger
    DiscordModule -.->|"logger = setup_logger(__name__)"| setup_logger
    MemoryModule -.->|"logger = setup_logger(__name__)"| setup_logger
    ToolsModule -.->|"logger = setup_logger(__name__)"| setup_logger
    SlashCommands -.->|"logger = setup_logger(__name__)"| setup_logger
```

**Sources:** [SAM/utility_scripts/system_logging.py:1-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L1-L36)

### Logging Examples in Practice

The TTS slash command demonstrates logging usage [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:9-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L9-L36):

```python
logger = setup_logger(__name__)

# Debug logging for command invocation
logger.debug(f'Command issued: tts by {interaction.user}, {text}')

# Error logging when TTS fails
logger.error('TTS Error')
```

Similarly, the cache command [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:10-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L10-L13) follows the same pattern:

```python
logger = setup_logger(__name__)
logger.debug(f'Command issued: cache {interaction.user}, amount: {amount}')
```

This consistent pattern ensures all SAM operations are observable through the unified logging infrastructure.

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:9-26](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L9-L26), [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:10-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L10-L36)

---

## Request Classification Infrastructure

While not strictly a utility function, the `classify_request` system [SAM/discord_module/determine_request.py:6-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/determine_request.py#L6-L19) serves as an infrastructure component that routes messages to appropriate handlers. This function:

1. Checks for message attachments via `get_message_attachments`
2. If attachments exist, returns `("attachment", message_attachments)`
3. Otherwise, tests if the message is a weather query via `is_weather_request`
4. Tests if it's a search query via `is_search_request`
5. Defaults to `("conversation",)` for standard chat

The function returns a tuple where the first element is the request type string and subsequent elements (if any) are type-specific data.

**Diagram: Request Classification Flow**

```mermaid
flowchart TD
    classify_request["classify_request(message, text)<br/>determine_request.py"]
    
    get_attachments["get_message_attachments(message)<br/>discord_helpers"]
    has_attach{{"Has<br/>attachments?"}}
    
    is_weather["is_weather_request(text)<br/>weather_determinator"]
    is_weather_check{{"Weather<br/>query?"}}
    
    is_search["is_search_request(text)<br/>internet_search_determinator"]
    is_search_check{{"Search<br/>query?"}}
    
    return_attachment["Return ('attachment', attachments)"]
    return_weather["Return ('weather_search',)"]
    return_search["Return ('search',)"]
    return_conversation["Return ('conversation',)"]
    
    classify_request --> get_attachments
    get_attachments --> has_attach
    
    has_attach -->|"Yes"| return_attachment
    has_attach -->|"No"| is_weather
    
    is_weather --> is_weather_check
    is_weather_check -->|"Yes"| return_weather
    is_weather_check -->|"No"| is_search
    
    is_search --> is_search_check
    is_search_check -->|"Yes"| return_search
    is_search_check -->|"No"| return_conversation
```

**Sources:** [SAM/discord_module/determine_request.py:1-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/determine_request.py#L1-L19)

---

## Configuration Namespace Utility

The cache slash command demonstrates a configuration utility pattern [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:19-27](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L19-L27):

```python
def ns(d: dict) -> SimpleNamespace:
    """Convert dict into a dot-accessible namespace (recursively)."""
    return SimpleNamespace(**{k: ns(v) if isinstance(v, dict) else v for k, v in d.items()})

config_dict = {
    "MASTER_USER_ID": os.getenv("MASTER_USER_ID"),
}
CONFIG = ns(config_dict)
```

This `ns` function recursively converts dictionaries into `SimpleNamespace` objects, enabling dot notation access (e.g., `CONFIG.MASTER_USER_ID`) instead of bracket notation (`CONFIG["MASTER_USER_ID"]`). The recursive implementation handles nested configuration structures.

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:19-27](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L19-L27)

---

## Web Console

SAM includes a web-based console interface for system monitoring and interaction. The web console is referenced in the high-level architecture diagrams as a secondary interface alongside Discord.

Based on the project structure documentation, the web console utilizes:
- HTML/JavaScript frontend
- p5.js library for visualization
- A TextField component for input

The web console provides an alternative interface to the Discord bot, though Discord remains the primary interaction method. Detailed documentation of the web console implementation is not available in the current file set.

For information about message logging that may be viewed through the web console, see [[Interaction Log System]].

---

## Summary

The utilities and infrastructure layer provides essential services that support SAM's core functionality:

| Component | Purpose | Key Functions |
|-----------|---------|---------------|
| Utility Functions | Data processing and formatting | `parse_mime_type`, `split_response`, `current_date_time` |
| Logging Infrastructure | Observability and debugging | `setup_logger`, `ColorFormatter` |
| Request Classification | Message routing | `classify_request` |
| Configuration Utilities | Type-safe config access | `ns` (namespace converter) |
| Web Console | Alternative UI | HTML/JS/p5.js interface |

These components are designed for reusability and maintain consistent patterns across the codebase, ensuring SAM's modules can share common functionality without duplicating code.

---
