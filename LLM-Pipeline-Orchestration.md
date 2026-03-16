# LLM Pipeline Orchestration

## Purpose and Scope

This document describes the `llm_chat` function, the main orchestration layer that coordinates all AI response processing in SAM. The function implements a five-stage pipeline that handles bot loop prevention, TTS detection, response generation, Discord response sending, and post-processing. This overview explains the high-level architecture and data flow through each stage.

For details on how responses are generated and requests are classified, see [[Message Routing & Filtering]] and [[LLM Pipeline Orchestration]]. For details on sending and post-processing, see [[LLM Generation & Prompt Construction]].

## Pipeline Entry Point

The `llm_chat` function serves as the single public entry point for all message processing after routing. It accepts two parameters:

| Parameter | Type | Description |
|-----------|------|-------------|
| `bot` | Discord Bot Instance | The Discord bot instance with access to channels and users |
| `message` | Discord Message | The incoming Discord message object to process |

The function is defined at [SAM/llm_module/llm_pipeline.py:25-79](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L25-L79) and orchestrates the complete message-to-response lifecycle.

**Sources:** [SAM/llm_module/llm_pipeline.py:25-79](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L25-L79)

## Five-Stage Pipeline Architecture

The pipeline processes messages through five sequential stages, each handling a distinct responsibility:

### Pipeline Stages Overview

```mermaid
flowchart TD
    Entry["llm_chat(bot, message)"]
    
    Stage1["Stage 1: Bot Loop Prevention"]
    Stage2["Stage 2: TTS Detection"]
    Stage3["Stage 3: Response Generation"]
    Stage4["Stage 4: Response Sending"]
    Stage5["Stage 5: Post-Processing"]
    
    Exit["Return"]
    
    Entry --> Stage1
    Stage1 -->|"Pass"| Stage2
    Stage1 -->|"Cooldown Active"| Exit
    
    Stage2 --> Stage3
    Stage3 -->|"No Response"| Exit
    Stage3 -->|"Response Generated"| Stage4
    
    Stage4 --> Stage5
    Stage5 --> Exit
```

**Sources:** [SAM/llm_module/llm_pipeline.py:25-79](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L25-L79)

### Stage Execution Flow

```mermaid
sequenceDiagram
    participant Router as "Message Router"
    participant Pipeline as "llm_chat"
    participant BotCooldown as "bot_message_cooldown"
    participant TTS as "message_is_tts"
    participant Generate as "_generate_response"
    participant Send as "_send_response"
    participant PostProc as "_post_process"
    participant Discord as "Discord Channel"
    
    Router->>Pipeline: "message"
    
    Note over Pipeline: "Stage 1: Bot Loop Prevention"
    Pipeline->>Pipeline: "Check message.author.bot"
    alt "Is Bot Message"
        Pipeline->>BotCooldown: "username"
        BotCooldown-->>Pipeline: "-1 (cooldown active)"
        Pipeline-->>Router: "return (no response)"
    end
    
    Note over Pipeline: "Stage 2: TTS Detection"
    Pipeline->>TTS: "message"
    TTS-->>Pipeline: "is_tts_message, message_content"
    
    Note over Pipeline: "Stage 3: Response Generation"
    Pipeline->>Discord: "async with channel.typing()"
    Pipeline->>Generate: "bot, message, message_content"
    Generate-->>Pipeline: "response object"
    
    alt "No Response"
        Pipeline-->>Router: "return"
    end
    
    Note over Pipeline: "Stage 4: Response Sending"
    Pipeline->>Send: "bot, message, response, is_tts_message"
    Send->>Discord: "message.reply() / send()"
    Send-->>Pipeline: "sent_message"
    
    Note over Pipeline: "Stage 5: Post-Processing"
    Pipeline->>PostProc: "bot, message, response, sent_message"
    PostProc->>PostProc: "Update cache, log message"
    PostProc-->>Pipeline: "complete"
    
    Pipeline-->>Router: "return"
```

**Sources:** [SAM/llm_module/llm_pipeline.py:25-79](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L25-L79)

## Stage 1: Bot Loop Prevention

Prevents infinite message loops when bot messages trigger responses from other bots or itself. When a message originates from a bot account, the system invokes `bot_message_cooldown` to enforce rate limiting.

```python
# Lines 41-44
if message.author.bot:
    result = bot_message_cooldown(username)
    if result == -1:
        return
```

The function returns `-1` when a bot is on cooldown, causing immediate pipeline termination without generating a response.

**Sources:** [SAM/llm_module/llm_pipeline.py:38-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L38-L44)

## Stage 2: TTS Detection

Detects Text-to-Speech requests and extracts clean message content. The `message_is_tts` function examines the message for TTS indicators (such as specific keywords or patterns) and returns both a boolean flag and the cleaned content.

```python
# Lines 49
is_tts_message, message_content = message_is_tts(message)
```

The cleaned content removes TTS-specific syntax while preserving the actual text to process. See [[Text-to-Speech (ElevenLabs)]] for detection logic details.

**Sources:** [SAM/llm_module/llm_pipeline.py:46-49](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L46-L49)

## Stage 3: Response Generation

Generates the AI response by invoking `_generate_response`, which classifies the request type and routes it to the appropriate handler. This stage operates within a Discord typing indicator context to provide visual feedback.

```python
# Lines 54-55
async with message.channel.typing():
    response = await _generate_response(bot, message, message_content)
```

The pipeline terminates if `_generate_response` returns `None`, indicating the request could not be processed. See [[Message Routing & Filtering]] for detailed routing logic.

**Sources:** [SAM/llm_module/llm_pipeline.py:51-58](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L51-L58)

## Stage 4: Response Sending

Sends the generated response to Discord via `_send_response`, which handles multi-part message splitting, reply behavior, and TTS audio attachment if requested.

```python
# Lines 63-68
sent_message = await _send_response(
    bot=bot,
    message=message,
    response=response,
    is_tts_message=is_tts_message
)
```

The function returns the first `sent_message` object for use in post-processing. See [[LLM Generation & Prompt Construction]] for sending logic details.

**Sources:** [SAM/llm_module/llm_pipeline.py:60-68](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L60-L68)

## Stage 5: Post-Processing

Updates the message history cache and logs the interaction to disk via `_post_process`. This ensures conversational context is maintained and all interactions are persisted for debugging.

```python
# Lines 73-78
await _post_process(
    bot=bot,
    message=message,
    response=response,
    sent_message=sent_message,
)
```

Post-processing appends both the user's message and the assistant's response to the channel's message cache, then creates a comprehensive markdown log file. See [[LLM Generation & Prompt Construction]] and [[Interaction Log System]] for details.

**Sources:** [SAM/llm_module/llm_pipeline.py:70-78](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L70-L78)

## Pipeline Helper Functions

The pipeline delegates to three private helper functions, each responsible for one of the core stages:

### Function Responsibilities

| Function | Lines | Responsibility |
|----------|-------|----------------|
| `_generate_response` | [85-148]() | Classifies request type and routes to appropriate handler (chat, attachment, weather, search) |
| `_send_response` | [154-193]() | Sends response parts to Discord, handles reply behavior, attaches TTS audio |
| `_post_process` | [200-236]() | Updates message cache with user and assistant messages, logs interaction to markdown |

### Helper Function Call Graph

```mermaid
graph TD
    llm_chat["llm_chat(bot, message)"]
    
    subgraph "Private Helper Functions"
        gen["_generate_response(bot, message, message_content)"]
        send["_send_response(bot, message, response, is_tts_message)"]
        post["_post_process(bot, message, response, sent_message)"]
    end
    
    subgraph "External Functions Called"
        cooldown["bot_message_cooldown(username)"]
        tts_detect["message_is_tts(message)"]
        classify["classify_request(message, message_content)"]
        download["download_attachments(message_attachments)"]
        llm_gen["llm_generate_response(bot, message)"]
        send_tts["send_tts(message, content, reply_target)"]
        log_msg["log_message(sent_message, thinking, user_msg, prompt, history, file_txt)"]
    end
    
    llm_chat --> cooldown
    llm_chat --> tts_detect
    llm_chat --> gen
    llm_chat --> send
    llm_chat --> post
    
    gen --> classify
    gen --> download
    gen --> llm_gen
    
    send --> send_tts
    
    post --> log_msg
```

**Sources:** [SAM/llm_module/llm_pipeline.py:1-237](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L1-L237)

## Response Object Structure

The pipeline operates on a standardized response object returned by `_generate_response` and consumed by subsequent stages. The object contains the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `content` | `list[str]` | Response text split into Discord-compatible message parts |
| `message` | `ChatResponse` | Ollama chat response object with `content` and optional `thinking` attributes |
| `history` | `deque` | Message history cache for the channel |
| `user` | `dict` | Processed user message in `{role: 'user', content: str}` format |
| `prompt` | `str` | Complete system prompt sent to the LLM |
| `file_txt` | `str` or `None` | Extracted text content from attachments, if any |

This structure enables each stage to access the data it needs without tight coupling to internal LLM implementation details.

**Sources:** [SAM/llm_module/llm_pipeline.py:200-236](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L200-L236)

## Pipeline Data Flow

The following diagram illustrates how data transforms as it flows through the pipeline stages:

```mermaid
flowchart LR
    Input["Discord Message"]
    
    subgraph "Stage 1"
        S1_In["message.author.bot"]
        S1_Out["continue / return"]
    end
    
    subgraph "Stage 2"
        S2_In["message"]
        S2_Out["is_tts_message<br/>message_content"]
    end
    
    subgraph "Stage 3"
        S3_In["bot, message,<br/>message_content"]
        S3_Out["response object:<br/>{content, message, history,<br/>user, prompt, file_txt}"]
    end
    
    subgraph "Stage 4"
        S4_In["response, is_tts_message"]
        S4_Out["sent_message"]
    end
    
    subgraph "Stage 5"
        S5_In["response, sent_message"]
        S5_Out["cache updated<br/>logs written"]
    end
    
    Output["Complete"]
    
    Input --> S1_In
    S1_In --> S1_Out
    S1_Out --> S2_In
    S2_In --> S2_Out
    S2_Out --> S3_In
    S3_In --> S3_Out
    S3_Out --> S4_In
    S4_In --> S4_Out
    S4_Out --> S5_In
    S5_In --> S5_Out
    S5_Out --> Output
```

**Sources:** [SAM/llm_module/llm_pipeline.py:25-236](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L25-L236)

## Error Handling and Edge Cases

The pipeline implements several early-exit conditions to handle edge cases:

1. **Bot Cooldown Active** (Stage 1): Returns immediately if `bot_message_cooldown` returns `-1` [SAM/llm_module/llm_pipeline.py:41-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L41-L44)
2. **No Response Generated** (Stage 3): Returns immediately if `_generate_response` returns `None` [SAM/llm_module/llm_pipeline.py:57-58](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L57-L58)
3. **Attachment Download Failure** (within `_generate_response`): Falls back to standard chat if `download_attachments` fails [SAM/llm_module/llm_pipeline.py:119-121](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L119-L121)

These early exits prevent unnecessary processing and resource consumption when requests cannot be fulfilled.

**Sources:** [SAM/llm_module/llm_pipeline.py:25-148](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L25-L148)

---

---

This document details the response generation stage of the LLM pipeline, specifically the `_generate_response` function and the LLM generation subsystem it coordinates. This stage determines how to process each user request by classifying the request type and routing it to appropriate handlers (attachment processing, deprecated tools, or default chat), then orchestrating the actual LLM response generation through Ollama.

For information about the overall pipeline stages, see [[Discord Bot Initialization & Event Handling]]. For details on the request classification logic, see [[LLM Pipeline Orchestration]]. For information about how responses are sent to Discord and post-processed, see [[LLM Generation & Prompt Construction]].

## Response Generation Overview

The `_generate_response` function [SAM/llm_module/llm_pipeline.py:85-148](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L85-L148) serves as the routing layer that determines which backend should handle each request. It operates in three steps:

1. **Classify the request** using `classify_request` to determine request type and extract attachments
2. **Route to the appropriate handler** based on request type (attachment, weather, search, or default)
3. **Return a standardized response object** containing content, message, prompt, and history

```mermaid
flowchart TD
    Entry["_generate_response(bot, message, message_content)"]
    
    Classify["classify_request(message, message_content)"]
    
    Entry --> Classify
    
    Classify --> ExtractType["Extract request_type and attachments"]
    
    ExtractType --> LogClass["logger.info: Classification and Content"]
    
    LogClass --> MatchType{"match request_type"}
    
    MatchType -->|"attachment"| DownloadPath["download_attachments(message_attachments)"]
    MatchType -->|"weather_search"| WeatherPath["logger.info: Weather search triggered"]
    MatchType -->|"search"| SearchPath["logger.info: Web search triggered"]
    MatchType -->|"default (_)"| DefaultPath["llm_generate_response(bot, message)"]
    
    DownloadPath --> CheckDownload{"gathered?"}
    CheckDownload -->|"False"| ErrorLog["logger.error: Attachment download failed"]
    CheckDownload -->|"True"| AttachGen["llm_generate_response(bot, message, gathered)"]
    
    ErrorLog --> DefaultPath
    
    WeatherPath --> DefaultPath
    SearchPath --> DefaultPath
    
    AttachGen --> Return["Return response object"]
    DefaultPath --> Return
```

**Diagram: Response Generation Routing Flow**

Sources: [SAM/llm_module/llm_pipeline.py:85-148](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L85-L148)

## Request Type Routing

The `_generate_response` function uses a `match` statement [SAM/llm_module/llm_pipeline.py:106-147](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L106-L147) to route requests to different processing paths based on the classification result.

### Attachment Processing

When `request_type` is `"attachment"` [SAM/llm_module/llm_pipeline.py:111-123](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L111-L123), the function:

1. Runs `download_attachments` in a thread executor to avoid blocking async operations
2. Checks if the download succeeded
3. On success: calls `llm_generate_response(bot, message, gathered)` with the downloaded attachment data
4. On failure: logs an error and falls back to default chat via `llm_generate_response(bot, message)`

The attachment data (`gathered`) is passed to the LLM generation function where it will be processed by `digest_attachments` and incorporated into the prompt.

```python
loop = asyncio.get_event_loop()
gathered = await loop.run_in_executor(
    None,
    download_attachments,
    message_attachments
)
```

Sources: [SAM/llm_module/llm_pipeline.py:111-123](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L111-L123)

### Deprecated Tool Paths

Two tool paths are currently disabled but remain in the codebase:

| Request Type | Status | Behavior |
|--------------|--------|----------|
| `weather_search` | Deprecated | Logs "Weather search triggered" and falls back to default chat |
| `search` | Deprecated | Logs "Web search triggered" and falls back to default chat |

Both paths [SAM/llm_module/llm_pipeline.py:130-141](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L130-L141) include commented-out calls to their respective tools (`weather_search` and `llm_internet_search`) with a TODO comment indicating they need to be rewritten. Currently, they both fall through to the default chat handler.

Sources: [SAM/llm_module/llm_pipeline.py:125-141](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L125-L141)

### Default Chat Path

The default case [SAM/llm_module/llm_pipeline.py:146-147](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L146-L147) handles all requests that don't match special types:

```python
case _:
    return await llm_generate_response(bot, message)
```

This path is also used as the fallback for failed attachment downloads and the currently-disabled tool paths.

Sources: [SAM/llm_module/llm_pipeline.py:146-147](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L146-L147)

## LLM Response Generation

The `llm_generate_response` function [SAM/llm_module/llm_generate.py:56-70](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L56-L70) orchestrates the complete LLM generation process. It serves as the primary interface between the pipeline and the Ollama API.

```mermaid
flowchart TD
    Entry["llm_generate_response(bot, message, attachments=None)"]
    
    GetCache["get_channel_message_cache(bot, message)"]
    Entry --> GetCache
    
    SortAttach["sort_attachments(attachments)"]
    GetCache --> SortAttach
    
    SortAttach --> ExtractData["Extract text_data and image_data"]
    
    ExtractData --> BuildPrompt["build_system_prompt(bot, message, message_cache, text_data)"]
    
    BuildPrompt --> ExtractPrompt["Extract full_prompt, system_prompt, message_cache, cached_user_message"]
    
    ExtractPrompt --> GenChat["llm_generate_chat_response(full_prompt, system_prompt, message_cache)"]
    
    GenChat --> AddFields["Add user and file_txt fields to response"]
    
    AddFields --> Return["Return complete response object"]
```

**Diagram: LLM Response Generation Process**

Sources: [SAM/llm_module/llm_generate.py:56-70](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L56-L70)

### Message Cache Retrieval

The function begins by retrieving the channel's message history cache using `get_channel_message_cache(bot, message)` [SAM/llm_module/llm_generate.py:57](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L57). This provides conversational context with up to 40 previous messages formatted as role/content pairs.

For details on the memory system, see [[In-Memory Channel Cache]].

Sources: [SAM/llm_module/llm_generate.py:57](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L57)

### Attachment Sorting

The `sort_attachments` function [SAM/llm_module/llm_generate.py:16-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L16-L25) processes attachment data by:

1. Calling `digest_attachments` to categorize files into text and image data
2. Joining text data into a single string
3. Returning `text_data_string` (combined text) and `image_data` (file paths)

Currently, image data is extracted but not used in the LLM call, as noted in the TODO comment [SAM/llm_module/llm_generate.py:61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L61): "re-add vision model for image attachments, right now we are just dropping it after getting the file path."

Sources: [SAM/llm_module/llm_generate.py:16-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L16-L25), [SAM/llm_module/llm_generate.py:59-61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L59-L61)

### Prompt Building

The `build_system_prompt` function [SAM/llm_module/llm_generate.py:28-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L28-L52) constructs the complete prompt structure:

1. **Creates system prompt** combining `personality_system_prompt` and `chat_history_system_prompt`
2. **Processes current user message** via `process_message(bot, message)`
3. **Creates display version** with "(NEW MESSAGE TO RESPOND TO)\n" prefix
4. **Creates cached version** for storage after response
5. **Appends text data** to both versions if attachments exist
6. **Assembles full prompt** as `[system_prompt, *message_cache, user_prompt]`

The function returns four components:

| Component | Purpose |
|-----------|---------|
| `full_prompt` | Complete message array for Ollama API |
| `system_prompt` | System instructions for logging |
| `message_cache` | Chat history for post-processing |
| `cached_user_message` | User message for cache storage |

Sources: [SAM/llm_module/llm_generate.py:28-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L28-L52)

## Chat Response Generation

The `llm_generate_chat_response` function [SAM/llm_module/llm_generate.py:73-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L73-L94) handles the actual API call and response processing.

```mermaid
flowchart TD
    Entry["llm_generate_chat_response(full_prompt, system_prompt, message_cache)"]
    
    AsyncThread["asyncio.to_thread(chat, ...)"]
    Entry --> AsyncThread
    
    OllamaCall["ollama.chat API Call"]
    AsyncThread --> OllamaCall
    
    OllamaCall --> Config["Model: CONFIG.MODEL_NAME<br/>Context: CONFIG.DEFAULT_CONTEXT<br/>Temperature: CONFIG.DEFAULT_TEMPERATURE<br/>think: True"]
    
    Config --> Response["Receive ChatResponse"]
    
    Response --> Clean["cleaned = response.message.content.replace(\"'\", \"\\\\'\")""]
    
    Clean --> Build["Build response dict"]
    
    Build --> SplitContent["content: split_response(cleaned)"]
    Build --> Message["message: response.message"]
    Build --> Prompt["prompt: system_prompt"]
    Build --> History["history: message_cache"]
    
    SplitContent --> Return["Return response dict"]
    Message --> Return
    Prompt --> Return
    History --> Return
```

**Diagram: Ollama Chat Response Generation**

Sources: [SAM/llm_module/llm_generate.py:73-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L73-L94)

### Ollama API Call

The function wraps the synchronous `ollama.chat` call in `asyncio.to_thread` [SAM/llm_module/llm_generate.py:75-85](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L75-L85) to prevent blocking the event loop. The API call includes:

- **model**: `CONFIG.MODEL_NAME` (configured as `"SAM"` which references `huihui_ai/deepseek-r1-abliterated`)
- **messages**: `full_prompt` (system prompt + history + current message)
- **options**:
  - `num_ctx`: `CONFIG.DEFAULT_CONTEXT` (16384 tokens)
  - `temperature`: `CONFIG.DEFAULT_TEMPERATURE` (0.5)
  - `think`: `True` (enables thinking/reasoning output in DeepSeek R1 models)
- **stream**: `False` (wait for complete response)

For configuration details, see [[In-Memory Channel Cache]].

Sources: [SAM/llm_module/llm_generate.py:75-85](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L75-L85), [SAM/llm_module/llm_create.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py)

### Response Processing

The function processes the Ollama response in two steps:

1. **Apostrophe escaping** [SAM/llm_module/llm_generate.py:87](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L87): Replaces `'` with `\'` to prevent syntax errors in downstream logging
2. **Response splitting** [SAM/llm_module/llm_generate.py:90](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L90): Calls `split_response(cleaned)` to chunk the text into Discord-compatible message lengths (≤2000 characters)

The `split_response` utility function is documented in [[Utility Scripts & Rate Limiting]].

Sources: [SAM/llm_module/llm_generate.py:87-90](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L87-L90)

## Response Object Structure

Both `llm_generate_response` and `llm_generate_chat_response` return a standardized dictionary structure that flows through the pipeline:

```python
{
    "content": List[str],        # Split response parts for Discord
    "message": ChatResponse,     # Raw Ollama response object
    "prompt": Dict[str, str],   # System prompt used
    "history": List[Dict],      # Message cache array
    "user": Dict[str, str],     # Cached user message
    "file_txt": str | None      # Attached text data
}
```

### Field Descriptions

| Field | Type | Source | Purpose |
|-------|------|--------|---------|
| `content` | `List[str]` | `llm_generate_chat_response` | Response text split into Discord message chunks |
| `message` | `ChatResponse` | `llm_generate_chat_response` | Complete Ollama response (includes `thinking` attribute) |
| `prompt` | `Dict[str, str]` | `llm_generate_chat_response` | System prompt with `role` and `content` keys |
| `history` | `List[Dict]` | `llm_generate_chat_response` | Message cache array for post-processing |
| `user` | `Dict[str, str]` | `llm_generate_response` | User message formatted for cache storage |
| `file_txt` | `str \| None` | `llm_generate_response` | Combined text from attachments or `None` |

The `message` field contains a `ChatResponse` object from the Ollama library, which includes a `thinking` attribute when the model is configured with `think: True`. This thinking process is extracted during post-processing [SAM/llm_module/llm_pipeline.py:226](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L226) using `getattr(msg, "thinking", "No Thinking")` for inclusion in message logs.

Sources: [SAM/llm_module/llm_generate.py:66-70](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L66-L70), [SAM/llm_module/llm_generate.py:89-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L89-L94), [SAM/llm_module/llm_pipeline.py:218-236](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L218-L236)

---

---

## Purpose and Scope

This document describes the request classification system that determines how incoming user messages should be processed. The `classify_request` function serves as the entry point to the tool integration layer, routing messages to specialized handlers (attachment processing, weather search, web search) or to standard conversation.

For information about the specific tool implementations that receive classified requests, see Weather Search Tool ([[User-Facing Commands]]) and Web Search Tool ([[Message Routing & Filtering]]). For details on how classified requests are routed through the message processing pipeline, see Message Processing Pipeline ([[Historical Message Collection & Processing]]).

**Sources:** [SAM/tools/determine_request.py:1-20](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py#L1-L20)

---

## Classification Architecture

The request classification system acts as a decision gateway between the message router and specialized processing systems. It implements a priority-based classification scheme where each message is evaluated sequentially against multiple classifiers until a match is found.

### System Position in Architecture

```mermaid
graph TB
    MessageRouter["message_router.py<br/>route_message()"]
    ClassifyRequest["determine_request.py<br/>classify_request()"]
    GetAttachments["discord_helpers.py<br/>get_message_attachments()"]
    IsWeather["weather_search_determinator.py<br/>is_weather_request()"]
    IsSearch["internet_search_determinator.py<br/>is_search_request()"]
    
    SAMCore["sam_message.py<br/>sam_message()"]
    WeatherTool["weather_tool.py<br/>llm_weather_search()"]
    SearchTool["internet_tool.py<br/>llm_internet_search()"]
    
    MessageRouter --> ClassifyRequest
    ClassifyRequest --> GetAttachments
    ClassifyRequest --> IsWeather
    ClassifyRequest --> IsSearch
    
    ClassifyRequest -->|"attachment"| SAMCore
    ClassifyRequest -->|"weather_search"| WeatherTool
    ClassifyRequest -->|"search"| SearchTool
    ClassifyRequest -->|"conversation"| SAMCore
```

**Diagram: Request Classification System Position**

The classifier receives messages from `route_message` and returns a tuple indicating the request type. Based on this classification, the message router dispatches to the appropriate handler.

**Sources:** [SAM/tools/determine_request.py:1-20](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py#L1-L20), High-Level System Architecture Diagram 1

---

## Classification Decision Flow

The `classify_request` function implements a waterfall classification pattern with early returns. Each classifier is evaluated in priority order, and the first match determines the request type.

### Decision Logic Flow

```mermaid
flowchart TD
    Start["classify_request(message, text)"]
    CheckAttach["get_message_attachments(message)"]
    HasAttach{"Has attachments?"}
    ReturnAttach["Return ('attachment', attachments)"]
    
    CheckWeather["is_weather_request(text)"]
    IsWeather{"Weather patterns<br/>detected?"}
    ReturnWeather["Return ('weather_search',)"]
    
    CheckSearch["is_search_request(text)"]
    IsSearch{"Search patterns<br/>detected?"}
    ReturnSearch["Return ('search',)"]
    
    ReturnConvo["Return ('conversation',)"]
    
    Start --> CheckAttach
    CheckAttach --> HasAttach
    HasAttach -->|Yes| ReturnAttach
    HasAttach -->|No| CheckWeather
    
    CheckWeather --> IsWeather
    IsWeather -->|True| ReturnWeather
    IsWeather -->|False| CheckSearch
    
    CheckSearch --> IsSearch
    IsSearch -->|True| ReturnSearch
    IsSearch -->|False| ReturnConvo
```

**Diagram: Classification Priority Waterfall**

The classification order establishes priority: attachments always take precedence, followed by weather requests, then search requests, with conversation as the default fallback.

**Sources:** [SAM/tools/determine_request.py:6-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py#L6-L19)

---

## Request Type Categories

The classifier returns one of four distinct request types, each represented as a tuple with specific structure:

| Request Type | Return Value | Return Structure | Condition |
|-------------|--------------|------------------|-----------|
| **Attachment** | `("attachment", message_attachments)` | 2-tuple with attachment list | Message contains files, images, or other attachments |
| **Weather Search** | `("weather_search",)` | 1-tuple | Text matches weather query patterns with location |
| **Web Search** | `("search",)` | 1-tuple | Text matches search intent patterns |
| **Conversation** | `("conversation",)` | 1-tuple | Default fallback when no other conditions match |

### Return Value Usage

The message router unpacks these tuples to determine dispatch behavior:

```python
# From the calling context in message_router.py
classification = classify_request(message, text)
request_type = classification[0]

if request_type == "attachment":
    attachments = classification[1]
    # Process with SAM Core including attachment data
elif request_type == "weather_search":
    # Route to weather tool
elif request_type == "search":
    # Route to web search tool
else:  # "conversation"
    # Route to standard SAM conversation
```

**Sources:** [SAM/tools/determine_request.py:6-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py#L6-L19)

---

## Attachment Detection

The attachment classifier executes first in the priority chain, ensuring that messages with file attachments are always processed through the attachment handling pipeline regardless of text content.

### Implementation

[SAM/tools/determine_request.py:7-10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py#L7-L10)

```python
message_attachments = get_message_attachments(message)

if message_attachments:
    return "attachment", message_attachments
```

### Behavior Characteristics

- **Priority:** Highest (evaluated first)
- **Detection Method:** Discord message object inspection via `get_message_attachments`
- **Return Value:** 2-tuple containing the string `"attachment"` and the attachments list
- **Attachment Types:** Images, text files, PDFs, and other Discord-supported file types

The `get_message_attachments` helper function from `discord_helpers.py` extracts attachment metadata from Discord message objects. When attachments are present, the classification short-circuits immediately without evaluating text content.

**Sources:** [SAM/tools/determine_request.py:1, 7-10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py:1, 7-10), [SAM/discord_functions/utility/discord_helpers.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/discord_helpers.py)

---

## Weather Request Detection

Weather request classification uses the `is_weather_request` function, which performs NLP-based pattern matching to identify weather queries that include location information.

### Classification Criteria

The weather determinator specifically requires:

1. **Weather-related keywords:** "weather", "temperature", "forecast", "hot", "cold", "rain", "snow", etc.
2. **Location information:** Must contain a geographic location (city, state, country)
3. **Interrogative intent:** Question structure or request for information

### Implementation

[SAM/tools/determine_request.py:12-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py#L12-L13)

```python
if is_weather_request(text):
    return ("weather_search",)
```

### Detection Examples

Based on test coverage in [SAM/tools/weather_search/weather_determinator/unit_tests/unit_test_weather_search.py:7-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/unit_tests/unit_test_weather_search.py#L7-L36):

| Text | Classified as Weather | Reason |
|------|----------------------|---------|
| "what is the weather in New York?" | ✓ Yes | Contains weather keyword + location |
| "is it cold in California?" | ✓ Yes | Contains weather descriptor + location |
| "how's the weather looking in Seattle?" | ✓ Yes | Contains weather query + location |
| "what's the weather today?" | ✗ No | Missing location information |
| "how cold is it outside?" | ✗ No | No specific location |
| "the temperature is pretty warm" | ✗ No | Statement, not query |

The determinator specifically rejects weather-related text that lacks location context, as the weather tool requires a geocodable location to function. This ensures the tool is only invoked when it can provide useful information.

**Sources:** [SAM/tools/determine_request.py:2-3, 12-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py:2-3, 12-13), [SAM/tools/weather_search/weather_determinator/unit_tests/unit_test_weather_search.py:7-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/unit_tests/unit_test_weather_search.py#L7-L36)

---

## Search Request Detection

Search request classification uses the `is_search_request` function, which employs regex-based pattern matching against configurable search intent patterns.

### Implementation

[SAM/tools/determine_request.py:15-16](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py#L15-L16)

```python
if is_search_request(text):
    return ("search",)
```

### Detection Methodology

The search determinator uses:

1. **Pattern matching:** Regex patterns defined in `search_patterns.json`
2. **Intent keywords:** "search", "look up", "find information about", "google", etc.
3. **Question patterns:** "what is", "who is", "when did", "where is" structures

Unlike weather detection, search patterns do not require specific structural elements beyond matching the defined patterns. Any text matching the search intent patterns triggers this classification.

### Behavior Characteristics

- **Priority:** Third (after attachments and weather)
- **Configuration:** Pattern-based, extensible via JSON configuration
- **Precision:** Higher false-positive tolerance than weather detection
- **Purpose:** Routes information lookup requests to Google search integration

The search classifier is intentionally permissive to ensure users can access web search functionality for general information queries that the LLM alone cannot answer with current knowledge.

**Sources:** [SAM/tools/determine_request.py:2, 15-16](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py:2, 15-16)

---

## Conversation Fallback

When no specialized classifier matches, the system defaults to the `"conversation"` classification, routing the message to standard SAM LLM processing.

### Implementation

[SAM/tools/determine_request.py:18-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py#L18-L19)

```python
# if none then just normal conversation
return ("conversation",)
```

### Fallback Characteristics

- **Priority:** Lowest (evaluated last)
- **Trigger Condition:** No attachments, no weather patterns, no search patterns
- **Processing Path:** Routed to `sam_message` for standard LLM interaction
- **Purpose:** Ensures every message receives a response

This fallback guarantees that the classification function always returns a valid request type. It represents the system's core functionality—conversational AI interaction—with specialized tools providing optional enhanced capabilities.

**Sources:** [SAM/tools/determine_request.py:18-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py#L18-L19)

---

## Integration with Message Pipeline

The classification system integrates into the broader message processing pipeline at a specific point after message filtering but before handler invocation.

### Pipeline Integration Flow

```mermaid
sequenceDiagram
    participant Router as message_router.py<br/>route_message()
    participant Classifier as determine_request.py<br/>classify_request()
    participant Weather as weather_search_determinator.py
    participant Search as internet_search_determinator.py
    participant Dispatch as Handler Dispatch
    
    Router->>Classifier: classify_request(message, text)
    Classifier->>Classifier: Check attachments
    alt Has attachments
        Classifier-->>Router: ("attachment", attachments)
        Router->>Dispatch: Route to sam_message
    else No attachments
        Classifier->>Weather: is_weather_request(text)
        alt Weather match
            Weather-->>Classifier: True
            Classifier-->>Router: ("weather_search",)
            Router->>Dispatch: Route to llm_weather_search
        else No weather match
            Classifier->>Search: is_search_request(text)
            alt Search match
                Search-->>Classifier: True
                Classifier-->>Router: ("search",)
                Router->>Dispatch: Route to llm_internet_search
            else No search match
                Classifier-->>Router: ("conversation",)
                Router->>Dispatch: Route to sam_message
            end
        end
    end
```

**Diagram: Classification Sequence in Message Pipeline**

The classifier acts as a synchronous decision function within the message router's execution flow. Each determinator function is called inline, and their boolean results drive the classification decision.

### Performance Considerations

The classification process is designed for minimal latency:

- **Attachment check:** O(1) - Direct Discord API property access
- **Weather detection:** O(1) - Precompiled regex pattern matching
- **Search detection:** O(1) - Precompiled regex pattern matching
- **Total overhead:** < 1ms for typical messages

The sequential evaluation with early returns ensures that only necessary determinators are invoked. Most messages (attachments) return after the first check, while conversation messages evaluate all three checks before falling through to the default.

**Sources:** [SAM/tools/determine_request.py:6-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py#L6-L19), High-Level System Architecture Diagram 2

---

## Summary

The request classification system provides a clean separation between message routing logic and specialized tool invocation. Key architectural decisions include:

| Design Choice | Rationale |
|--------------|-----------|
| **Priority-based waterfall** | Ensures deterministic classification with clear precedence |
| **Tuple return values** | Simple, type-safe interface for router integration |
| **Attachment-first priority** | Prevents text patterns from overriding file handling |
| **Conversation fallback** | Guarantees every message receives appropriate handling |
| **Separate determinator modules** | Isolates pattern matching logic for independent testing |

The system successfully balances simplicity with extensibility. Adding new request types requires implementing a new determinator function and inserting it at the appropriate priority level in the waterfall. The tuple-based interface remains stable as new types are added.

**Sources:** [SAM/tools/determine_request.py:1-20](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/determine_request.py#L1-L20)

---

---

## Purpose and Scope

This document describes the final two stages of the Core LLM Pipeline: **response sending** (stage 4) and **post-processing** (stage 5). These stages handle the delivery of generated AI responses to Discord and subsequent system updates including message cache management and comprehensive logging.

For information about earlier pipeline stages, see [[Discord Bot Initialization & Event Handling]]. For details on how responses are generated, see [[Message Routing & Filtering]]. For logging infrastructure details, see [[Utility Scripts & Rate Limiting]].

---

## Pipeline Context

The response sending and post-processing stages execute after the LLM has generated a response in the `_generate_response` function. The `llm_chat` orchestrator invokes these stages sequentially:

```
3. Generate AI response → _generate_response()
4. Send response to Discord → _send_response()
5. Post-processing → _post_process()
```

Both functions are private helper functions called exclusively by the `llm_chat` orchestrator and operate on a standardized response object returned by `_generate_response`.

**Sources:** [SAM/llm_module/llm_pipeline.py:25-78](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L25-L78)

---

## Response Object Structure

The `_send_response` and `_post_process` functions operate on a response dictionary returned by the LLM generation layer. Understanding this structure is critical to understanding the sending and post-processing logic.

### Response Dictionary Schema

| Key | Type | Description |
|-----|------|-------------|
| `content` | `list[str]` | List of message parts (split for Discord's 2000 char limit) |
| `message` | `ChatResponse` | Raw Ollama ChatResponse object with `content` and optional `thinking` |
| `history` | `deque` | Channel's message history cache (reference to in-memory cache) |
| `user` | `dict` | Processed user message in format `{'role': 'user', 'content': str}` |
| `prompt` | `str` | Complete system prompt used for generation |
| `file_txt` | `str` or `None` | Extracted text from attachments, if any |

The `content` field contains the actual text to send to Discord, pre-split into chunks. The `message` field preserves the raw LLM response for logging purposes, including the optional `thinking` attribute (internal reasoning from models like DeepSeek R1).

**Sources:** [SAM/llm_module/llm_pipeline.py:154-236](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L154-L236)

---

## Response Sending (_send_response)

The `_send_response` function handles the delivery of AI-generated responses to Discord, managing multipart messages and TTS audio generation.

### Function Signature

```
async def _send_response(bot, message, response, is_tts_message)
```

**Parameters:**
- `bot`: Discord bot instance
- `message`: Original Discord message object being replied to
- `response`: Response dictionary from `_generate_response`
- `is_tts_message`: Boolean indicating if TTS audio should be generated

**Returns:** The first `discord.Message` object sent (used for reply chaining and logging)

### Discord Message Sending Flow

```mermaid
flowchart TD
    Start["_send_response()"] --> Extract["Extract response['content']<br/>(list of message parts)"]
    Extract --> Loop["Iterate parts with enumerate()"]
    
    Loop --> CheckFirst{"i == 0?<br/>(First part)"}
    
    CheckFirst -->|Yes| CheckBot{"message.author.bot?"}
    CheckBot -->|No| Reply["message.reply(part)<br/>suppress_embeds=True<br/>mention_author=False"]
    CheckBot -->|Yes| Send1["message.channel.send(part)<br/>suppress_embeds=True"]
    
    CheckFirst -->|No| SendN["message.channel.send(part)<br/>suppress_embeds=True"]
    
    Reply --> Store["Store as sent_message"]
    Send1 --> Store
    
    Store --> CheckMore{"More parts?"}
    SendN --> CheckMore
    
    CheckMore -->|Yes| Loop
    CheckMore -->|No| CheckTTS{"is_tts_message?"}
    
    CheckTTS -->|Yes| TTS["send_tts(message,<br/>response_content[0],<br/>reply_target=sent_message)"]
    CheckTTS -->|No| Return["Return sent_message"]
    
    TTS --> Return
```

**Sources:** [SAM/llm_module/llm_pipeline.py:154-193](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L154-L193)

### Message Sending Behavior

The function implements distinct sending strategies based on message position and author type:

#### First Message Part (i == 0)

- **Non-bot messages:** Uses `message.reply()` to create a threaded reply relationship
  - Sets `mention_author=False` to avoid pinging the user
  - Sets `suppress_embeds=True` to prevent automatic link previews
  
- **Bot messages:** Uses `message.channel.send()` to avoid self-reply loops
  - Bot messages occur when a bot triggers the pipeline (passes cooldown check)

#### Subsequent Message Parts (i > 0)

All subsequent parts use `message.channel.send()` without reply chaining. This creates a sequence of messages in the channel rather than a nested reply tree.

**Code Reference:** [SAM/llm_module/llm_pipeline.py:163-183](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L163-L183)

### Text-to-Speech Integration

If `is_tts_message` is `True` and `response_content` is non-empty, the function calls `send_tts()` with:

- The original message (for context/channel)
- The first response content part only (`response_content[0]`)
- The `sent_message` as the reply target (TTS audio attaches to the bot's response)

The TTS system is documented in detail at [[Text-to-Speech (ElevenLabs)]].

**Code Reference:** [SAM/llm_module/llm_pipeline.py:186-191](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L186-L191)

### Return Value

The function returns `sent_message`, which is the Discord message object from the first sent part. This object is used by:

1. **TTS system:** As the `reply_target` for audio attachment
2. **Post-processing:** For extracting message metadata during logging

**Sources:** [SAM/llm_module/llm_pipeline.py:154-193](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L154-L193)

---

## Post-Processing (_post_process)

The `_post_process` function handles system state updates after a response has been sent to Discord. It performs two critical operations: updating the in-memory message cache and persisting interaction metadata to disk.

### Function Signature

```
async def _post_process(bot, message, response, sent_message)
```

**Parameters:**
- `bot`: Discord bot instance
- `message`: Original user message
- `response`: Response dictionary from `_generate_response`
- `sent_message`: First Discord message sent by `_send_response`

**Returns:** None (performs side effects only)

### Post-Processing Data Flow

```mermaid
flowchart LR
    Start["_post_process()"] --> GetHistory["Extract chat_history<br/>from response['history']"]
    
    GetHistory --> GetUser["Extract user_message<br/>from response['user']"]
    
    GetUser --> AppendUser["chat_history.append(user_message)"]
    
    AppendUser --> BuildBot["Build bot_message dict:<br/>role='assistant'<br/>content=response['message'].content"]
    
    BuildBot --> AppendBot["chat_history.append(bot_message)"]
    
    AppendBot --> PrepLog["Prepare user_message_log dict:<br/>id, content, name"]
    
    PrepLog --> ExtractThink["Extract thinking attribute<br/>from response['message']"]
    
    ExtractThink --> LogCall["log_message(sent_message,<br/>thinking, user_message_log,<br/>prompt, chat_history, file_txt)"]
    
    LogCall --> End["End"]
```

**Sources:** [SAM/llm_module/llm_pipeline.py:200-236](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L200-L236)

### Message Cache Updates

The post-processing stage appends both the user message and assistant response to the channel's message history cache. This cache is a `deque` with `maxlen=40` stored in the global `channels_dict`.

#### Cache Update Sequence

1. **Extract history reference:** `chat_history = response.get("history")`
   - This is a direct reference to the channel's deque, not a copy
   
2. **Append user message:** `chat_history.append(user_message)`
   - The `user_message` is extracted from `response.get("user")`
   - Format: `{'role': 'user', 'content': str}`
   
3. **Build assistant message:** 
   ```python
   bot_message = {
       'role': 'assistant', 
       'content': response.get("message").content
   }
   ```
   - Uses the actual LLM output from `response["message"].content`
   
4. **Append assistant message:** `chat_history.append(bot_message)`

Because `chat_history` is a reference to the in-memory deque, these append operations directly mutate the global message cache. Subsequent messages in the channel will include this exchange in their context.

**Code Reference:** [SAM/llm_module/llm_pipeline.py:208-216](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L208-L216)

### Logging Metadata Preparation

The function prepares structured metadata for the comprehensive message logging system:

#### User Message Log Dictionary

```python
user_message_log = {
    "id": message.id,           # Discord snowflake ID
    "content": message.clean_content,  # Content without markdown mentions
    "name": message.author.name        # Display name
}
```

This captures the original user message separately from the processed version in the cache.

#### Thinking Extraction

DeepSeek R1 and similar models include a `thinking` attribute containing internal reasoning. The code safely extracts this:

```python
msg = response.get("message")
thinking = getattr(msg, "thinking", "No Thinking")
```

If the model doesn't provide thinking, it defaults to `"No Thinking"`.

**Code Reference:** [SAM/llm_module/llm_pipeline.py:218-226](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L218-L226)

### Log Message Invocation

The function calls the comprehensive logging system with all interaction metadata:

```python
await log_message(
    sent_message,           # Discord message object (for ID, timestamp)
    thinking,               # LLM internal reasoning
    user_message_log,       # User metadata
    response.get("prompt"), # Complete system prompt used
    chat_history,           # Full conversation history
    response.get("file_txt") # Attachment text (if any)
)
```

This creates a markdown file in `SAM/message_logs/logs/` containing a complete reconstruction of the interaction. See [[Interaction Log System]] for details on the logging format and storage.

**Code Reference:** [SAM/llm_module/llm_pipeline.py:228-235](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L228-L235)

**Sources:** [SAM/llm_module/llm_pipeline.py:200-236](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L200-L236)

---

## Integration with Pipeline Orchestrator

The `llm_chat` function coordinates the sending and post-processing stages after response generation completes:

```mermaid
sequenceDiagram
    participant Orchestrator as llm_chat
    participant Gen as _generate_response
    participant Send as _send_response
    participant Post as _post_process
    participant Discord
    participant Cache as channels_dict
    participant Log as log_message
    
    Orchestrator->>Gen: Generate response
    Gen-->>Orchestrator: response dict
    
    Note over Orchestrator: Stage 4: Sending
    Orchestrator->>Send: _send_response(bot, message, response, is_tts)
    
    Send->>Discord: message.reply(part) or channel.send(part)
    Discord-->>Send: sent_message
    
    opt TTS enabled
        Send->>Discord: send_tts(message, content, sent_message)
    end
    
    Send-->>Orchestrator: sent_message
    
    Note over Orchestrator: Stage 5: Post-processing
    Orchestrator->>Post: _post_process(bot, message, response, sent_message)
    
    Post->>Cache: Append user_message
    Post->>Cache: Append bot_message
    
    Post->>Log: log_message(sent_message, thinking, user_log, prompt, history, file_txt)
    
    Post-->>Orchestrator: None
```

**Sources:** [SAM/llm_module/llm_pipeline.py:25-78](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L25-L78)

---

## Message Suppression Settings

Both `_send_response` message sending calls consistently use these Discord parameters:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `suppress_embeds` | `True` | Prevents Discord from auto-generating embeds for URLs in responses |
| `mention_author` | `False` | Prevents the bot from pinging the user when replying |

The `suppress_embeds` setting is particularly important because LLM responses may contain URLs that would otherwise generate large embed previews, cluttering the channel. The `mention_author` setting reduces notification spam for users.

**Sources:** [SAM/llm_module/llm_pipeline.py:167-182](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L167-L182)

---

## Error Handling

The sending and post-processing stages assume the response object is well-formed. Error handling occurs upstream:

- **Response validation:** `_generate_response` returns `None` if generation fails
- **Early return:** `llm_chat` checks `if not response: return` before calling `_send_response`
- **Logging failures:** Logged during the generation stage, not during sending/post-processing

The `_send_response` and `_post_process` functions do not implement additional error handling, relying on the orchestrator's early-return pattern.

**Code Reference:** [SAM/llm_module/llm_pipeline.py:56-58](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L56-L58)

**Sources:** [SAM/llm_module/llm_pipeline.py:25-78](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L25-L78)

---

## Summary

The response sending and post-processing stages complete the LLM pipeline's five-stage process:

1. **_send_response** delivers multipart AI responses to Discord using reply threading for the first message and channel sends for subsequent parts, with optional TTS audio generation
2. **_post_process** updates the in-memory message cache with both user and assistant messages, then persists comprehensive interaction metadata to disk via `log_message`

Together, these stages ensure that AI responses reach users promptly while maintaining system state consistency and comprehensive audit trails for debugging and analysis.

**Sources:** [SAM/llm_module/llm_pipeline.py:154-236](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L154-L236)

---
