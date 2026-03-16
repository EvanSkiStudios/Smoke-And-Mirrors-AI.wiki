# Core Architecture & Message Pipeline

The Core LLM Pipeline is the central orchestration layer for all AI interactions in SAM. The `llm_chat` function in `llm_pipeline.py` serves as the main entry point, coordinating the complete lifecycle of a message from initial receipt through response generation, delivery, and post-processing. This pipeline integrates the Discord Module, LLM Module, Memory Module, and Tools subsystem into a unified control flow.

This page provides an architectural overview of the pipeline. For detailed information about specific stages, see:
- Pipeline orchestration and stage sequencing: [[Discord Bot Initialization & Event Handling]]
- Response generation and routing logic: [[Message Routing & Filtering]]
- Request classification mechanisms: [[LLM Pipeline Orchestration]]
- Response delivery and post-processing: [[LLM Generation & Prompt Construction]]

For LLM integration details (models, prompts, generation), see [[Memory & Conversation History]].

---

## Pipeline Architecture

The Core LLM Pipeline implements a sequential five-stage architecture that processes each incoming Discord message through a standardized control flow.

### Main Pipeline Stages

```mermaid
flowchart TD
    Entry["llm_chat(bot, message)<br/>Entry Point"]
    
    Stage1["Stage 1:<br/>Bot Loop Prevention"]
    Stage2["Stage 2:<br/>TTS Detection & Content Cleaning"]
    Stage3["Stage 3:<br/>Response Generation"]
    Stage4["Stage 4:<br/>Response Sending"]
    Stage5["Stage 5:<br/>Post-Processing"]
    
    Exit["Return/Complete"]
    
    Entry --> Stage1
    Stage1 -->|"bot_message_cooldown()"| Stage2
    Stage2 -->|"message_is_tts()"| Stage3
    Stage3 -->|"_generate_response()"| CheckResponse{{"response exists?"}}
    CheckResponse -->|"No"| Exit
    CheckResponse -->|"Yes"| Stage4
    Stage4 -->|"_send_response()"| Stage5
    Stage5 -->|"_post_process()"| Exit
    
    Stage1 -.->|"Early return<br/>if cooldown active"| Exit
```

**Sources:** [SAM/llm_module/llm_pipeline.py:25-78](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L25-L78)

The pipeline enforces sequential processing through Discord's `async with message.channel.typing()` context manager, providing visual feedback during generation.

| Stage | Function | Purpose | Can Early Exit |
|-------|----------|---------|----------------|
| 1 | Bot Loop Prevention | Prevents infinite bot-to-bot conversations using `bot_message_cooldown` | Yes |
| 2 | TTS Detection | Identifies TTS requests and strips TTS markers from content | No |
| 3 | Response Generation | Routes request to appropriate backend and generates response | Yes (if generation fails) |
| 4 | Response Sending | Delivers multipart responses to Discord with optional TTS | No |
| 5 | Post-Processing | Updates memory cache and logs interaction | No |

**Sources:** [SAM/llm_module/llm_pipeline.py:25-78](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L25-L78)

---

## Response Generation Flow

The `_generate_response` function implements a routing layer that classifies incoming requests and dispatches them to specialized backends.

### Request Routing Architecture

```mermaid
flowchart LR
    Input["_generate_response(bot, message, message_content)"]
    
    Classify["classify_request(message, message_content)"]
    
    Router{{"request_type"}}
    
    AttachmentPath["Route: attachment<br/>download_attachments()<br/>→ llm_generate_response()"]
    WeatherPath["Route: weather_search<br/>(Currently Disabled)<br/>→ llm_generate_response()"]
    SearchPath["Route: search<br/>(Currently Disabled)<br/>→ llm_generate_response()"]
    DefaultPath["Route: default<br/>llm_generate_response()"]
    
    Response["Returns:<br/>response object"]
    
    Input --> Classify
    Classify -->|"request_type, *attachments"| Router
    
    Router -->|"attachment"| AttachmentPath
    Router -->|"weather_search"| WeatherPath
    Router -->|"search"| SearchPath
    Router -->|"_"| DefaultPath
    
    AttachmentPath --> Response
    WeatherPath --> Response
    SearchPath --> Response
    DefaultPath --> Response
```

**Sources:** [SAM/llm_module/llm_pipeline.py:85-148](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L85-L148)

### Request Type Handling

The pipeline uses a `match` statement to route based on `request_type` returned by `classify_request`:

| Request Type | Trigger Condition | Handler | Current Status |
|--------------|------------------|---------|----------------|
| `"attachment"` | Message contains image/file attachments | `download_attachments` → `llm_generate_response` | Active |
| `"weather_search"` | Weather-related query detected | `weather_search` | **Disabled** - Falls back to default chat |
| `"search"` | Web search query detected | `llm_internet_search` | **Disabled** - Falls back to default chat |
| `_` (default) | All other messages | `llm_generate_response` | Active |

**Sources:** [SAM/llm_module/llm_pipeline.py:106-148](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L106-L148)

**Note:** Lines 125-141 show that weather and web search tools are currently disabled with the comment `"all of the tools are old and outdated and need rewritten"`. These routes immediately fall back to `llm_generate_response`.

---

## Response Object Structure

The pipeline operates on a standardized response object returned by generation functions. This object flows through stages 3-5 of the pipeline.

### Response Object Schema

```mermaid
graph TB
    ResponseObj["response: dict"]
    
    Content["'content': list[str]<br/>Multipart message text"]
    History["'history': deque<br/>Chat history from cache"]
    User["'user': dict<br/>Processed user message"]
    Message["'message': object<br/>LLM response object"]
    Prompt["'prompt': str<br/>Complete prompt sent to LLM"]
    FileTxt["'file_txt': str | None<br/>Attachment text content"]
    
    MessageContent["message.content: str<br/>Response text"]
    MessageThinking["message.thinking: str<br/>Reasoning traces (optional)"]
    
    ResponseObj --> Content
    ResponseObj --> History
    ResponseObj --> User
    ResponseObj --> Message
    ResponseObj --> Prompt
    ResponseObj --> FileTxt
    
    Message --> MessageContent
    Message --> MessageThinking
```

**Sources:** [SAM/llm_module/llm_pipeline.py:159, 208-235](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py:159, 208-235)

### Field Descriptions

| Field | Type | Purpose | Used In |
|-------|------|---------|---------|
| `content` | `list[str]` | Response text split into Discord-sendable chunks | `_send_response` (line 159) |
| `history` | `deque` | Channel's message history cache reference | `_post_process` (line 208, 213) |
| `user` | `dict` | Normalized user message with `role` and `content` | `_post_process` (line 212) |
| `message` | `object` | LLM response object with `.content` and `.thinking` attributes | `_post_process` (line 215, 226) |
| `prompt` | `str` | Complete prompt string sent to LLM | `log_message` (line 232) |
| `file_txt` | `str \| None` | Extracted text from attachments | `log_message` (line 234) |

**Sources:** [SAM/llm_module/llm_pipeline.py:200-236](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L200-L236)

The `message` object is generated by the LLM integration layer (see [[LLM Generation & Prompt Construction]]) and may contain a `thinking` attribute for reasoning traces, accessed via `getattr(msg, "thinking", "No Thinking")` (line 226).

---

## Response Delivery

The `_send_response` function handles multipart message delivery to Discord with special handling for the first message and TTS integration.

### Discord Send Logic

```mermaid
flowchart TD
    Start["_send_response(bot, message, response, is_tts_message)"]
    
    ExtractContent["Extract response['content']<br/>(list of parts)"]
    
    IterateParts["Iterate through parts with index"]
    
    CheckFirst{{"i == 0 &&<br/>not message.author.bot"}}
    CheckFirstBot{{"i == 0"}}
    
    SendReply["message.reply(part)<br/>suppress_embeds=True<br/>mention_author=False<br/>Store as sent_message"]
    SendChannel["message.channel.send(part)<br/>suppress_embeds=True<br/>Store as sent_message"]
    SendFollow["message.channel.send(part)<br/>suppress_embeds=True"]
    
    CheckTTS{{"is_tts_message &&<br/>response_content"}}
    
    SendTTS["send_tts(message, response_content[0], sent_message)"]
    
    Return["Return sent_message"]
    
    Start --> ExtractContent
    ExtractContent --> IterateParts
    IterateParts --> CheckFirst
    CheckFirst -->|"Yes"| SendReply
    CheckFirst -->|"No"| CheckFirstBot
    CheckFirstBot -->|"Yes"| SendChannel
    CheckFirstBot -->|"No"| SendFollow
    
    SendReply --> CheckTTS
    SendChannel --> CheckTTS
    SendFollow --> IterateParts
    
    CheckTTS -->|"Yes"| SendTTS
    CheckTTS -->|"No"| Return
    SendTTS --> Return
```

**Sources:** [SAM/llm_module/llm_pipeline.py:154-193](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L154-L193)

### Send Behavior Rules

| Condition | Message Index | Author Type | Send Method | Stores Result |
|-----------|--------------|-------------|-------------|---------------|
| First part | `i == 0` | Not bot | `message.reply()` | Yes (`sent_message`) |
| First part | `i == 0` | Bot | `message.channel.send()` | Yes (`sent_message`) |
| Later parts | `i > 0` | Any | `message.channel.send()` | No |

**Sources:** [SAM/llm_module/llm_pipeline.py:163-183](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L163-L183)

TTS is only sent for the first part of the response (line 186-191), using `sent_message` as the reply target.

---

## Post-Processing

The `_post_process` function updates the memory cache and logs the complete interaction for debugging and analysis.

### Post-Process Operations

```mermaid
flowchart TD
    Start["_post_process(bot, message, response, sent_message)"]
    
    GetHistory["chat_history = response['history']"]
    GetUser["user_message = response['user']"]
    
    AppendUser["chat_history.append(user_message)"]
    
    CreateBot["bot_message = {<br/>'role': 'assistant',<br/>'content': response['message'].content<br/>}"]
    
    AppendBot["chat_history.append(bot_message)"]
    
    PrepareLog["Prepare user_message_log dict:<br/>- id: message.id<br/>- content: message.clean_content<br/>- name: message.author.name"]
    
    ExtractThinking["thinking = getattr(response['message'], 'thinking', 'No Thinking')"]
    
    LogCall["await log_message(<br/>sent_message,<br/>thinking,<br/>user_message_log,<br/>response['prompt'],<br/>chat_history,<br/>response['file_txt']<br/>)"]
    
    Complete["Complete"]
    
    Start --> GetHistory
    GetHistory --> GetUser
    GetUser --> AppendUser
    AppendUser --> CreateBot
    CreateBot --> AppendBot
    AppendBot --> PrepareLog
    PrepareLog --> ExtractThinking
    ExtractThinking --> LogCall
    LogCall --> Complete
```

**Sources:** [SAM/llm_module/llm_pipeline.py:200-236](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L200-L236)

### Memory Cache Update

The cache update process (lines 208-216) maintains conversational context:

1. **Retrieve history reference**: `chat_history = response.get("history")` - this is the channel's deque
2. **Append user message**: `chat_history.append(user_message)` - the normalized user message dict
3. **Append assistant message**: `chat_history.append(bot_message)` - the generated response

This updates the in-memory cache (see [[In-Memory Channel Cache]]) so future interactions include this exchange.

**Sources:** [SAM/llm_module/llm_pipeline.py:208-216](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L208-L216)

### Logging

The `log_message` call (lines 228-235) persists:
- The sent Discord message object
- LLM thinking/reasoning traces
- User message metadata (id, content, name)
- Complete prompt sent to LLM
- Complete chat history at time of generation
- Attachment text content (if any)

For logging format and storage details, see [[Interaction Log System]].

**Sources:** [SAM/llm_module/llm_pipeline.py:218-235](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L218-L235)

---

## Integration Points

The Core LLM Pipeline serves as the integration hub for all major subsystems:

```mermaid
graph TB
    Pipeline["llm_chat()<br/>Core LLM Pipeline"]
    
    Discord["Discord Module"]
    LLM["LLM Module"]
    Memory["Memory Module"]
    Tools["Tools Subsystem"]
    Logging["Message Logging"]
    
    BotManager["bot_message_cooldown<br/>(discord_bot_users_manager)"]
    DownloadAttach["download_attachments<br/>(download_discord_attachments)"]
    ClassifyReq["classify_request<br/>(determine_request)"]
    
    GenerateResp["llm_generate_response<br/>(llm_generate)"]
    GenerateChat["llm_generate_chat_response<br/>(llm_generate)"]
    
    ProcessMsg["process_message<br/>(process_message)"]
    
    TTS["message_is_tts, send_tts<br/>(tts_message_helpers)"]
    Weather["weather_search<br/>(weather_tool)"]
    WebSearch["llm_internet_search<br/>(internet_tool)"]
    
    LogMsg["log_message<br/>(log_message)"]
    
    Discord --> BotManager
    Discord --> DownloadAttach
    Discord --> ClassifyReq
    
    LLM --> GenerateResp
    LLM --> GenerateChat
    
    Memory --> ProcessMsg
    
    Tools --> TTS
    Tools --> Weather
    Tools --> WebSearch
    
    Logging --> LogMsg
    
    Pipeline --> BotManager
    Pipeline --> DownloadAttach
    Pipeline --> ClassifyReq
    Pipeline --> GenerateResp
    Pipeline --> ProcessMsg
    Pipeline --> TTS
    Pipeline --> LogMsg
```

**Sources:** [SAM/llm_module/llm_pipeline.py:3-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L3-L13)

### Imported Dependencies

| Import | Module | Purpose | Used In Stage |
|--------|--------|---------|---------------|
| `bot_message_cooldown` | `discord_module.discord_functions.discord_bot_users_manager` | Bot loop prevention | Stage 1 (line 42) |
| `download_attachments` | `discord_module.discord_functions.utility.download_discord_attachments` | Attachment processing | Stage 3 (line 115) |
| `classify_request` | `discord_module.determine_request` | Request type classification | Stage 3 (line 94) |
| `llm_generate_response` | `llm_module.llm_generate` | LLM response generation | Stage 3 (lines 121-147) |
| `llm_generate_chat_response` | `llm_module.llm_generate` | Alternative LLM generation | (Not currently used) |
| `process_message` | `memory_module.process_message` | Message normalization | Stage 5 (commented, line 211) |
| `message_is_tts` | `tools.text_to_speech.tts_message_helpers` | TTS detection | Stage 2 (line 49) |
| `send_tts` | `tools.text_to_speech.tts_message_helpers` | TTS delivery | Stage 4 (line 187) |
| `log_message` | `message_logs.log_message` | Interaction logging | Stage 5 (line 228) |

**Sources:** [SAM/llm_module/llm_pipeline.py:1-18](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L1-L18)

The pipeline acts as a thin orchestration layer, delegating specialized tasks to subsystem modules while maintaining a clean, sequential control flow.

---
