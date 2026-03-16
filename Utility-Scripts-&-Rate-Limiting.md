# Utility Scripts & Rate Limiting

This page documents general-purpose utility functions and data structures that support core functionality across SAM. These utilities are defined in [SAM/utility_scripts/utility.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py). They provide text processing, MIME type parsing, and timestamp formatting capabilities used throughout the system.

For attachment-specific processing workflows, see [[Vision & Image Processing]]. For logging infrastructure utilities, see [[Utility Scripts & Rate Limiting]].

## Overview

The utility module provides four key components:

| Component | Purpose | Primary Use Cases |
|-----------|---------|-------------------|
| `MimeType` | NamedTuple for structured MIME data | Attachment content type parsing |
| `parse_mime_type()` | Parse MIME type strings | Attachment processing, content classification |
| `split_response()` | Chunk long text into parts | Discord message length limits (2000 chars) |
| `current_date_time()` | Generate formatted timestamps | Prompt construction, system context |

Sources: [SAM/utility_scripts/utility.py:1-63](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L1-L63)

## MimeType Data Structure

The `MimeType` NamedTuple provides a structured representation of parsed MIME types with three fields:

```python
class MimeType(NamedTuple):
    media_type: str      # Top-level type (e.g., 'text', 'image')
    media_subtype: str   # Subtype (e.g., 'plain', 'webp')
    params: dict[str, str]  # MIME parameters (e.g., {'charset': 'utf-8'})
```

This structure is used to represent content types for Discord attachments, enabling type-specific processing logic (e.g., separating images from text files).

**Example Representation:**

For the MIME string `"text/plain; charset=utf-8"`:

```python
MimeType(
    media_type='text',
    media_subtype='plain',
    params={'charset': 'utf-8'}
)
```

Sources: [SAM/utility_scripts/utility.py:6-15](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L6-L15)

## MIME Type Parsing

```mermaid
flowchart LR
    Input["MIME String<br/>'image/webp'<br/>'text/plain; charset=utf-8'"]
    Parse["parse_mime_type()"]
    Split1["Split on ';'<br/>(type vs params)"]
    Split2["Split type on '/'<br/>(media_type/media_subtype)"]
    ParseParams["Parse params<br/>(key=value pairs)"]
    Output["MimeType NamedTuple"]
    
    Input --> Parse
    Parse --> Split1
    Split1 --> Split2
    Split1 --> ParseParams
    Split2 --> Output
    ParseParams --> Output
```

### parse_mime_type Function

The `parse_mime_type()` function parses MIME type strings into structured `MimeType` objects. It handles both simple MIME types (`image/png`) and those with parameters (`text/html; charset=utf-8`).

**Algorithm:**

1. **Split on semicolon** [SAM/utility_scripts/utility.py:25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L25): Separate the type portion from parameters
2. **Parse type/subtype** [SAM/utility_scripts/utility.py:26](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L26): Split on `/` to extract media type and subtype
3. **Parse parameters** [SAM/utility_scripts/utility.py:28-33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L28-L33): Extract key-value pairs from parameter string
4. **Return MimeType** [SAM/utility_scripts/utility.py:35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L35): Construct and return the NamedTuple

**Parameter Parsing Details:**

Parameters are semicolon-separated `key=value` pairs. The function:
- Splits the parameter string on semicolons
- Strips whitespace from each item
- Partitions on `=` to extract key and value
- Only includes parameters with both key and value present

Sources: [SAM/utility_scripts/utility.py:18-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L18-L35)

## Response Splitting

```mermaid
flowchart TD
    Input["Long Response String<br/>(length > max_len)"]
    Check{"Length < max_len?"}
    ReturnSingle["Return [response]"]
    InitLoop["Initialize chunks = []"]
    WhileLoop{"len(response)<br/>> max_len?"}
    FindSplit["Find last space or newline<br/>within max_len chars"]
    NoBreak{"Split index<br/>found?"}
    UseSplit["split_index = found position"]
    UseMax["split_index = max_len"]
    Chunk["Append chunk[:split_index].rstrip()"]
    Update["response = response[split_index:].lstrip()"]
    Final["Append remaining response"]
    Return["Return chunks list"]
    
    Input --> Check
    Check -->|Yes| ReturnSingle
    Check -->|No| InitLoop
    InitLoop --> WhileLoop
    WhileLoop -->|Yes| FindSplit
    FindSplit --> NoBreak
    NoBreak -->|Yes| UseSplit
    NoBreak -->|No| UseMax
    UseSplit --> Chunk
    UseMax --> Chunk
    Chunk --> Update
    Update --> WhileLoop
    WhileLoop -->|No| Final
    Final --> Return
```

### split_response Function

The `split_response()` function chunks long text responses into parts that fit within Discord's 2000-character message limit. It attempts to split at natural boundaries (spaces or newlines) to maintain readability.

**Function Signature:**

```python
def split_response(response, max_len=2000) -> list[str]
```

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `response` | `str` | Required | The text to split |
| `max_len` | `int` | `2000` | Maximum length per chunk |

**Splitting Strategy:**

1. **Short-circuit** [SAM/utility_scripts/utility.py:39-40](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L39-L40): If response is already under `max_len`, return it as a single-item list
2. **Find split point** [SAM/utility_scripts/utility.py:45](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L45): Search backwards from `max_len` for the last space or newline
3. **Fallback to hard split** [SAM/utility_scripts/utility.py:46-48](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L46-L48): If no natural break is found, split exactly at `max_len`
4. **Trim whitespace** [SAM/utility_scripts/utility.py:49-50](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L49-L50): Strip trailing whitespace from chunks and leading whitespace from remaining text
5. **Iterate** [SAM/utility_scripts/utility.py:43-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L43-L52): Repeat until all text is processed

This ensures responses are split at readable boundaries while guaranteeing compliance with Discord's message length restrictions.

Sources: [SAM/utility_scripts/utility.py:38-53](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L38-L53)

## Date and Time Formatting

### current_date_time Function

The `current_date_time()` function generates a human-readable timestamp string used for providing temporal context to the LLM.

**Function Signature:**

```python
def current_date_time() -> str
```

**Output Format:**

```
"The current date is [Month Day, Year]. The current time is [Hour:Minute AM/PM]."
```

**Example Output:**

```
"The current date is January 15, 2025. The current time is 03:45 PM."
```

**Implementation Details:**

- Uses `datetime.datetime.now()` to get current timestamp [SAM/utility_scripts/utility.py:58](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L58)
- Date formatted as `"%B %d, %Y"` (e.g., "January 15, 2025") [SAM/utility_scripts/utility.py:59](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L59)
- Time formatted as `"%I:%M %p"` (e.g., "03:45 PM") [SAM/utility_scripts/utility.py:60](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L60)
- Returns complete formatted string [SAM/utility_scripts/utility.py:62](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L62)

This format is designed to be easily understood by both the LLM and humans reviewing logs.

Sources: [SAM/utility_scripts/utility.py:56-62](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L56-L62)

## Usage Across SAM

```mermaid
graph TB
    subgraph Utilities["utility.py"]
        ParseMime["parse_mime_type()"]
        SplitResp["split_response()"]
        DateTime["current_date_time()"]
        MimeType["MimeType NamedTuple"]
    end
    
    subgraph Attachments["Attachment Processing"]
        Digest["digest_attachments()"]
        Download["download_attachments()"]
    end
    
    subgraph Response["Response Handling"]
        SendResp["_send_response()"]
        Pipeline["LLM Pipeline"]
    end
    
    subgraph Prompts["Prompt Construction"]
        PromptBuilder["Prompt Builder"]
        SystemContext["System Context"]
    end
    
    Digest --> ParseMime
    Digest --> MimeType
    Download --> ParseMime
    Download --> MimeType
    
    SendResp --> SplitResp
    
    PromptBuilder --> DateTime
    SystemContext --> DateTime
    Pipeline --> PromptBuilder
```

### parse_mime_type and MimeType Usage

**Primary Usage: Attachment Processing**

The `parse_mime_type()` function and `MimeType` structure are used in attachment processing workflows to:

1. **Classify content types**: Determine if an attachment is an image, text file, or other media
2. **Route processing**: Separate image attachments for vision processing vs. text attachments for direct inclusion
3. **Extract metadata**: Parse charset and other parameters for proper text decoding

These functions are invoked by:
- `digest_attachments()` in attachment processing logic
- `download_attachments()` for content type validation

### split_response Usage

**Primary Usage: Discord Message Sending**

The `split_response()` function is used in the `_send_response()` function (see [[LLM Pipeline Orchestration]]) to handle LLM responses that exceed Discord's 2000-character limit. When the response is too long:

1. The response is split into chunks
2. Each chunk is sent as a separate Discord message
3. Chunks are split at natural boundaries to maintain readability

### current_date_time Usage

**Primary Usage: LLM Prompt Context**

The `current_date_time()` function provides temporal awareness to the LLM by:

1. **Including in system prompts**: Adding date/time context to the LLM's knowledge
2. **Logging timestamps**: Marking when interactions occurred
3. **Time-aware responses**: Enabling SAM to reference the current date/time in responses

This is integrated into the prompt construction pipeline (see [[LLM Generation & Prompt Construction]]).

Sources: [SAM/utility_scripts/utility.py:1-63](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L1-L63)

## Function Reference Summary

| Function | Input | Output | Purpose |
|----------|-------|--------|---------|
| `parse_mime_type(mime: str)` | MIME type string | `MimeType` | Parse MIME type into structured format |
| `split_response(response, max_len=2000)` | Text string, optional max length | `list[str]` | Split long text into chunks |
| `current_date_time()` | None | `str` | Generate formatted timestamp string |

| Data Structure | Fields | Purpose |
|----------------|--------|---------|
| `MimeType` | `media_type`, `media_subtype`, `params` | Structured MIME type representation |

Sources: [SAM/utility_scripts/utility.py:1-63](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L1-L63)

---

---

## Purpose and Scope

This document describes SAM's operational logging infrastructure, which provides consistent console-based logging and debugging capabilities across all modules. The logging system is implemented in `SAM/utility_scripts/system_logging.py` and consists of two primary components:

1. **setup_logger**: A factory function that creates consistently configured logger instances
2. **ColorFormatter**: A custom formatter that adds ANSI color codes for visual log level differentiation

This page focuses exclusively on the operational logging infrastructure. For information about message logging (persisting interaction data to markdown files), see [[Interaction Log System]].

**Sources:** [SAM/utility_scripts/system_logging.py:1-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L1-L36)

---

## Architecture Overview

SAM's operational logging infrastructure is implemented in `SAM/utility_scripts/system_logging.py` and provides standardized console output across all modules.

### Logging Infrastructure Components

```mermaid
graph TB
    subgraph system_logging["system_logging.py"]
        setup_logger["setup_logger(name, level)"]
        ColorFormatter["ColorFormatter class"]
        
        ColorFormatter -->|"defines"| COLORS["COLORS dict<br/>(level→ANSI code)"]
        ColorFormatter -->|"defines"| format_method["format(record)"]
        
        setup_logger -->|"creates"| StreamHandler["logging.StreamHandler(sys.stdout)"]
        setup_logger -->|"instantiates"| formatter_instance["ColorFormatter instance"]
        StreamHandler -->|"configured with"| formatter_instance
        setup_logger -->|"returns"| logger_instance["logging.Logger"]
        logger_instance -->|"has"| StreamHandler
    end
    
    subgraph consumers["Consumer Modules"]
        tts_py["tts.py"]
        cache_py["cache.py"]
        other_modules["(other modules)"]
    end
    
    tts_py -->|"logger = setup_logger(__name__)"| setup_logger
    cache_py -->|"logger = setup_logger(__name__)"| setup_logger
    other_modules -->|"logger = setup_logger(__name__)"| setup_logger
    
    logger_instance -->|"logger.debug/info/error"| console_output["Colored console output"]
```

**Operational Logging Infrastructure Architecture**

The system provides a centralized configuration mechanism through `setup_logger`, ensuring all modules use consistent formatting and output targets.

**Sources:** [SAM/utility_scripts/system_logging.py:1-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L1-L36)

---

## Operational Logging System

### setup_logger Function

The `setup_logger` function serves as a centralized logger factory that creates consistently configured `logging.Logger` instances throughout the codebase.

```mermaid
graph LR
    call["Module calls setup_logger(__name__)"]
    
    call --> check{"Logger already<br/>has handlers?"}
    
    check -->|"No"| create_handler["Create StreamHandler<br/>(sys.stdout)"]
    check -->|"Yes"| return_existing["Return existing logger"]
    
    create_handler --> apply_formatter["Apply ColorFormatter"]
    apply_formatter --> set_level["Set level to DEBUG"]
    set_level --> attach["Attach handler to logger"]
    attach --> disable_propagate["Set propagate = False"]
    disable_propagate --> return_new["Return configured logger"]
```

**Logger Creation Flow**

**Function Signature and Configuration:**

| Aspect | Value | Location |
|--------|-------|----------|
| **Function Signature** | `setup_logger(name: str, level=logging.DEBUG)` | [SAM/utility_scripts/system_logging.py:21](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L21) |
| **Default Level** | `logging.DEBUG` | [SAM/utility_scripts/system_logging.py:21](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L21) |
| **Output Target** | `sys.stdout` | [SAM/utility_scripts/system_logging.py:23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L23) |
| **Handler Type** | `logging.StreamHandler` | [SAM/utility_scripts/system_logging.py:23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L23) |
| **Format String** | `"%(asctime)s [%(levelname)s] %(message)s"` | [SAM/utility_scripts/system_logging.py:24](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L24) |
| **Propagation** | `False` | [SAM/utility_scripts/system_logging.py:33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L33) |

The function prevents duplicate handler registration by checking `if not logger.handlers` before adding handlers [SAM/utility_scripts/system_logging.py:31](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L31). This ensures that repeated calls to `setup_logger` with the same module name do not create multiple output streams.

**Usage Pattern:**

```python
from utility_scripts.system_logging import setup_logger

logger = setup_logger(__name__)
logger.debug("Debug message")
logger.info("Info message")
logger.warning("Warning message")
logger.error("Error message")
```

**Sources:** [SAM/utility_scripts/system_logging.py:21-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L21-L35)

---

## Color Formatting

### ColorFormatter Class

The `ColorFormatter` class extends `logging.Formatter` to provide ANSI color-coded console output, making log levels immediately distinguishable during development and monitoring.

```mermaid
graph TB
    record["LogRecord object"]
    
    record --> get_level["Get record.levelno"]
    get_level --> lookup["Lookup color in COLORS dict"]
    
    lookup --> debug_color["DEBUG → Cyan (\\033[36m)"]
    lookup --> info_color["INFO → Bright White (\\033[97m)"]
    lookup --> warning_color["WARNING → Yellow (\\033[33m)"]
    lookup --> error_color["ERROR → Red (\\033[31m)"]
    lookup --> critical_color["CRITICAL → Red Background (\\033[41m)"]
    
    debug_color --> format_msg["Format message with<br/>base formatter"]
    info_color --> format_msg
    warning_color --> format_msg
    error_color --> format_msg
    critical_color --> format_msg
    
    format_msg --> wrap["Wrap in color codes:<br/>{color}{message}{RESET}"]
    wrap --> output["Return formatted string"]
```

**Color Formatting Process**

### COLORS Dictionary Mapping

The `ColorFormatter.COLORS` dictionary maps Python logging levels to ANSI escape codes:

| Log Level | Dictionary Key | ANSI Code | Color | Line Reference |
|-----------|----------------|-----------|-------|----------------|
| `logging.DEBUG` | `logging.DEBUG` | `"\033[36m"` | Cyan | [SAM/utility_scripts/system_logging.py:7](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/36m"` | Cyan | [SAM/utility_scripts/system_logging.py#L7) |
| `logging.INFO` | `logging.INFO` | `"\033[97m"` | Bright White | [SAM/utility_scripts/system_logging.py:8](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/97m"` | Bright White | [SAM/utility_scripts/system_logging.py#L8) |
| `logging.WARNING` | `logging.WARNING` | `"\033[33m"` | Yellow | [SAM/utility_scripts/system_logging.py:9](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/33m"` | Yellow | [SAM/utility_scripts/system_logging.py#L9) |
| `logging.ERROR` | `logging.ERROR` | `"\033[31m"` | Red | [SAM/utility_scripts/system_logging.py:10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/31m"` | Red | [SAM/utility_scripts/system_logging.py#L10) |
| `logging.CRITICAL` | `logging.CRITICAL` | `"\033[41m"` | Red background | [SAM/utility_scripts/system_logging.py:11](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/41m"` | Red background | [SAM/utility_scripts/system_logging.py#L11) |

The `RESET` constant (`"\033[0m"`) is defined at [SAM/utility_scripts/system_logging.py:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/0m"`) is defined at [SAM/utility_scripts/system_logging.py#L13) and appended after each formatted message to prevent color bleeding.

**Format Output Example:**

```
2024-01-15 14:32:18,456 [INFO] Logged: 1234567890
2024-01-15 14:32:19,123 [ERROR] TTS Error
```

The format string `"%(asctime)s [%(levelname)s] %(message)s"` is defined at [SAM/utility_scripts/system_logging.py:24](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L24).

**Sources:** [SAM/utility_scripts/system_logging.py:5-18](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L5-L18)

---

## Usage Patterns Across Modules

### Standard Integration Pattern

Every module that requires logging follows this pattern:

```mermaid
graph LR
    module_file["Module file<br/>(e.g., tts.py)"]
    
    module_file -->|"1. Import"| import_setup["from utility_scripts.system_logging<br/>import setup_logger"]
    
    import_setup -->|"2. Initialize"| create_logger["logger = setup_logger(__name__)"]
    
    create_logger -->|"3. Use"| log_calls["logger.debug(...)<br/>logger.info(...)<br/>logger.error(...)"]
```

**Module Logging Integration Pattern**

### Example Implementations

**TTS Slash Command:**

The TTS cog demonstrates debug and error level logging:

| Action | Log Level | Line |
|--------|-----------|------|
| Logger initialization | N/A | [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:12](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L12) |
| Command invocation | `DEBUG` | [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:21](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L21) |
| TTS generation failure | `ERROR` | [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:26](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L26) |

**Cache Slash Command:**

The Cache cog logs administrative actions:

| Action | Log Level | Line |
|--------|-----------|------|
| Logger initialization | N/A | [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L13) |
| Command invocation | `DEBUG` | [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L36) |

**Common Usage Pattern:**

```python
from utility_scripts.system_logging import setup_logger

logger = setup_logger(__name__)
logger.debug(f'Command issued: tts by {interaction.user}, {text}')
logger.error('TTS Error')
```

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:9-26](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L9-L26), [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:10-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L10-L36)

---

## Relationship to Message Logging

The operational logging infrastructure documented on this page is distinct from the message logging system. While `setup_logger` provides console-based operational logging, message logging persists interaction data to markdown files for audit and debugging purposes.

The message logging system is documented in detail on [[Interaction Log System]]. The only connection between the two systems is that the message logging module uses `setup_logger` to log successful file writes to the console:

```python
# From message_logs/log_message.py
logger = setup_logger(__name__)
# Later...
logger.info(f"Logged: {sent_message.id}")
```

**Message Logging vs Operational Logging:**

| Aspect | Operational Logging (this page) | Message Logging ([[Interaction Log System]]) |
|--------|--------------------------------|---------------------------|
| **Module** | `utility_scripts/system_logging.py` | `message_logs/log_message.py` |
| **Purpose** | Real-time console monitoring | Persistent interaction audit |
| **Output** | Colored console text via `sys.stdout` | Markdown files in `message_logs/logs/` |
| **Data Captured** | Log level, timestamp, message | User input, LLM thinking, response, history, prompts |
| **Usage** | All modules via `setup_logger(__name__)` | LLM pipeline post-processing |

**Sources:** [SAM/utility_scripts/system_logging.py:1-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L1-L36)

---

## Logger Lifecycle

### Initialization and Execution Sequence

```mermaid
sequenceDiagram
    participant module as "Module (e.g., tts.py)"
    participant setup_logger_func as "setup_logger()"
    participant logging_lib as "logging.getLogger()"
    participant handler as "StreamHandler"
    participant formatter as "ColorFormatter"
    participant stdout as "sys.stdout"
    
    module->>setup_logger_func: "setup_logger(__name__)"
    setup_logger_func->>handler: "logging.StreamHandler(sys.stdout)"
    setup_logger_func->>formatter: "ColorFormatter(format_str)"
    setup_logger_func->>handler: "handler.setFormatter(formatter)"
    
    setup_logger_func->>logging_lib: "logging.getLogger(name)"
    logging_lib-->>setup_logger_func: "logger instance"
    
    setup_logger_func->>setup_logger_func: "if not logger.handlers:"
    
    alt handlers list is empty
        setup_logger_func->>logging_lib: "logger.addHandler(handler)"
        setup_logger_func->>logging_lib: "logger.setLevel(level)"
        setup_logger_func->>logging_lib: "logger.propagate = False"
    end
    
    setup_logger_func-->>module: "return logger"
    
    Note over module: Logger ready for use
    
    module->>logging_lib: "logger.debug('message')"
    logging_lib->>formatter: "format(LogRecord)"
    formatter->>formatter: "Apply ANSI color code"
    formatter-->>handler: "colored string"
    handler->>stdout: "Write to console"
```

**setup_logger Initialization and Usage Flow**

This sequence implements a guard against duplicate handlers at [SAM/utility_scripts/system_logging.py:31](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L31). The `propagate = False` setting at [SAM/utility_scripts/system_logging.py:33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L33) prevents log messages from bubbling up to parent loggers.

**Sources:** [SAM/utility_scripts/system_logging.py:21-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L21-L35)

---

## Integration with Core Systems

### System-Wide Adoption Pattern

```mermaid
graph TB
    subgraph system_logging_module["SAM/utility_scripts/system_logging.py"]
        setup_logger_function["setup_logger(name, level)"]
        ColorFormatter_class["ColorFormatter"]
    end
    
    subgraph discord_cogs["SAM/discord_module/.../cogs/slash_commands/"]
        tts_logger["tts.py:12<br/>logger = setup_logger(__name__)"]
        cache_logger["cache.py:13<br/>logger = setup_logger(__name__)"]
    end
    
    subgraph other_modules["Other SAM Modules"]
        various_loggers["(Multiple modules)<br/>logger = setup_logger(__name__)"]
    end
    
    tts_logger -->|"import from"| setup_logger_function
    cache_logger -->|"import from"| setup_logger_function
    various_loggers -->|"import from"| setup_logger_function
    
    setup_logger_function -->|"uses"| ColorFormatter_class
    
    tts_logger -->|"logger.debug()<br/>logger.error()"| console_output["Colored Console Output"]
    cache_logger -->|"logger.debug()"| console_output
    various_loggers -->|"logger.debug/info/error()"| console_output
```

**Logger Instantiation Across Modules**

The standardized import pattern ensures consistent logging behavior. Each module calls `setup_logger(__name__)` to obtain a logger instance named after the module's fully qualified path.

**Sources:** [SAM/utility_scripts/system_logging.py:21-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L21-L35), [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:9-12](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L9-L12), [SAM/discord_module/discord_functions/cogs/slash_commands/cache.py:10-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/cache.py#L10-L13)

---

## Summary

The logging infrastructure provides SAM with comprehensive observability through:

1. **Centralized Configuration**: `setup_logger` ensures consistent behavior
2. **Visual Differentiation**: `ColorFormatter` enables rapid log scanning
3. **Persistent Audit Trail**: Message logging creates detailed interaction records
4. **Modular Integration**: Standardized import pattern across all subsystems

This two-tier approach separates operational concerns (real-time monitoring) from analytical needs (debugging and audit), providing both immediate feedback and long-term traceability.

---
