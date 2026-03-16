# Text-to-Speech (ElevenLabs)

## Overview

The Text-to-Speech (TTS) system converts text into audio files using the ElevenLabs API. The system provides two trigger mechanisms: an inline `(tts)` keyword detector via `message_is_tts()` and a `/tts` slash command. Audio files are generated asynchronously and delivered as MP3 attachments in Discord messages.

---

## System Architecture

The TTS integration consists of three primary components that work together to detect TTS requests, generate audio, and deliver it to Discord:

### TTS System Architecture

```mermaid
graph TB
    subgraph TriggerLayer["Trigger Layer"]
        SlashCmd["TTS.tts()<br/>slash command"]
        InlineDetector["message_is_tts()"]
    end
    
    subgraph ProcessingLayer["Processing Layer"]
        SendTTS["send_tts()"]
        TextFilter["Text Filtering<br/>asterisk removal"]
    end
    
    subgraph GenerationLayer["Generation Layer"]
        CoreTTS["text_to_speech()"]
        CleanText["clean_text()"]
        APICall["ElevenLabs API<br/>client.text_to_speech.convert()"]
    end
    
    subgraph DeliveryLayer["Delivery Layer"]
        FileWrite["Write .mp3 file"]
        DiscordSend["discord.File attachment"]
        Cleanup["os.remove()"]
    end
    
    SlashCmd --> CoreTTS
    InlineDetector --> SendTTS
    
    SendTTS --> TextFilter
    TextFilter --> CoreTTS
    
    CoreTTS --> CleanText
    CoreTTS --> APICall
    
    APICall --> FileWrite
    FileWrite --> DiscordSend
    DiscordSend --> Cleanup
```

**Sources:** [SAM/tools/text_to_speech/elevenlabs_voice.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/elevenlabs_voice.py), [SAM/tools/text_to_speech/tts_message_helpers.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/tts_message_helpers.py), [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:1-41](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L1-L41)

---

## Trigger Mechanisms

### Inline TTS Detection

The `message_is_tts()` function detects messages containing the `(tts)` keyword using case-insensitive regex matching. When detected, the keyword is stripped from the message content before processing.

| Function | Location | Pattern | Behavior |
|----------|----------|---------|----------|
| `message_is_tts()` | `tools/text_to_speech/tts_message_helpers.py` | `r"\(tts\)"` (case-insensitive) | Returns `(is_tts_message: bool, cleaned_content: str)` |

**Integration Point:** Called in `llm_pipeline.py` at [SAM/llm_module/llm_pipeline.py:49](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L49):
```python
is_tts_message, message_content = message_is_tts(message)
```

### Inline TTS Detection Flow

```mermaid
flowchart LR
    Input["message.content"]
    
    RegexCheck["re.search()<br/>r'\(tts\)'<br/>re.IGNORECASE"]
    
    Strip["re.sub()<br/>remove pattern"]
    
    OutputTrue["(True, cleaned_content)"]
    OutputFalse["(False, original_content)"]
    
    Input --> RegexCheck
    RegexCheck -->|"Match Found"| Strip
    Strip --> OutputTrue
    
    RegexCheck -->|"No Match"| OutputFalse
```

**Sources:** [SAM/tools/text_to_speech/tts_message_helpers.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/tts_message_helpers.py), [SAM/llm_module/llm_pipeline.py:49](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L49)

### Slash Command Interface

The `/tts` command provides explicit TTS generation without requiring inline keywords.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `text` | str | Yes | Text to convert to speech |

**Implementation:** The `TTS` cog class implements the slash command at [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:19-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L19-L36).

**Key implementation details:**
- Uses `await interaction.response.defer()` to prevent timeout during audio generation
- Calls `text_to_speech(text, file_name=text)` to generate audio
- Sends result via `interaction.followup.send(file=discord.File(tts_file))`
- Deletes file immediately after sending via `os.remove(tts_file)`
- Includes Easter egg: 1/100 chance to respond with YouTube link on error

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:19-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L19-L36)

---

## Audio Generation Pipeline

### Text Sanitization

The `clean_text()` function in `elevenlabs_voice.py` prepares input text for use as file names by removing special characters and limiting length.

**Sanitization Rules:**
1. Remove content within `*...*` (italics markers) and `[...]` (brackets)
2. Strip special characters: `! ? @ $ % ^ & " ; :`
3. Collapse multiple spaces to single space
4. Trim to maximum 14 characters
5. Default to `'text_to_speech'` if result is empty

**Sources:** [SAM/tools/text_to_speech/elevenlabs_voice.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/elevenlabs_voice.py)

### ElevenLabs API Configuration

The core `text_to_speech()` function uses the following configuration:

### ElevenLabs Configuration Flow

```mermaid
graph TB
    subgraph EnvConfig["Environment Configuration"]
        EnvVars[".env file"]
        APIKey["ELEVENLABS_API_KEY"]
        VoiceID["ELEVENLABS_VOICE_ID"]
    end
    
    subgraph ClientInit["ElevenLabs Client Initialization"]
        Client["ElevenLabs(api_key)"]
    end
    
    subgraph ConvParams["Conversion Parameters"]
        Model["model_id: eleven_v3"]
        Format["output_format: mp3_44100_128"]
        Settings["VoiceSettings object"]
    end
    
    subgraph VoiceSettings["VoiceSettings Parameters"]
        Stability["stability: 0.0"]
        Similarity["similarity_boost: 1.0"]
        Style["style: 0.0"]
        Boost["use_speaker_boost: True"]
        Speed["speed: 1.0"]
    end
    
    EnvVars --> APIKey
    EnvVars --> VoiceID
    
    APIKey --> Client
    
    Client --> Model
    Client --> Format
    Client --> Settings
    
    Settings --> Stability
    Settings --> Similarity
    Settings --> Style
    Settings --> Boost
    Settings --> Speed
```

**API Parameters:**

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `model_id` | `"eleven_v3"` | ElevenLabs voice model version |
| `output_format` | `"mp3_44100_128"` | 44.1kHz sample rate, 128kbps bitrate |
| `stability` | `0.0` | Maximum voice variability |
| `similarity_boost` | `1.0` | Maximum voice consistency |
| `style` | `0.0` | No stylistic enhancement |
| `use_speaker_boost` | `True` | Enhance speaker clarity |
| `speed` | `1.0` | Normal playback speed |

**Sources:** [SAM/tools/text_to_speech/elevenlabs_voice.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/elevenlabs_voice.py)

### Asynchronous Generation

The `text_to_speech()` function implements async execution to avoid blocking Discord bot operations.

### Async TTS Generation Sequence

```mermaid
sequenceDiagram
    participant Caller
    participant text_to_speech
    participant asyncio
    participant _blocking_tts
    participant ElevenLabs
    participant FileSystem
    
    Caller->>text_to_speech: "await text_to_speech(text, file_name)"
    text_to_speech->>asyncio: "asyncio.to_thread(_blocking_tts)"
    
    asyncio->>_blocking_tts: "Execute in thread pool"
    _blocking_tts->>ElevenLabs: "client.text_to_speech.convert()"
    
    ElevenLabs-->>_blocking_tts: "Audio stream (generator)"
    _blocking_tts->>_blocking_tts: "b''.join(audio)"
    _blocking_tts->>FileSystem: "Write bytes to .mp3 file"
    
    FileSystem-->>_blocking_tts: "File path"
    _blocking_tts-->>asyncio: "Return file path"
    asyncio-->>text_to_speech: "File path"
    text_to_speech-->>Caller: "Return file path or None"
```

**Key Implementation Details:**
- Blocking API call wrapped in `asyncio.to_thread()` to execute in thread pool
- Audio stream collected via `b"".join(audio)`
- File written to `{clean_text(file_name)}.mp3`
- Returns absolute path via `os.path.abspath()`

**Sources:** [SAM/tools/text_to_speech/elevenlabs_voice.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/elevenlabs_voice.py)

---

## Error Handling

### API Error Management

The system handles two categories of errors:

| Exception Type | Handling | Location |
|----------------|----------|----------|
| `ApiError` | Log status code and response body, return `None` | `elevenlabs_voice.py` |
| Generic `Exception` | Log with stack trace, return `None` | `elevenlabs_voice.py` |

**Caller Responsibilities:**
- Check for `None` return value from `text_to_speech()`
- Provide user-facing error message
- `/tts` command sends "Error making TTS. Probably out of cash." at [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L32)
- `send_tts()` helper sends "Error making TTS."

**Sources:** [SAM/tools/text_to_speech/elevenlabs_voice.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/elevenlabs_voice.py), [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:25-33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L25-L33), [SAM/tools/text_to_speech/tts_message_helpers.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/tts_message_helpers.py)

---

## Message Delivery Integration

### Response Formatting

The `send_tts()` helper applies text filtering before generation:

**Filter Pattern:** `r"\*(.*?)\*"` → `r"[\1]"`

This converts Discord italic markers (`*text*`) to bracket notation (`[text]`) to prevent TTS pronunciation issues.

**Integration with LLM Pipeline:** The `_send_response()` function in `llm_pipeline.py` calls `send_tts()` when `is_tts_message` is `True`, passing the first part of the response content at [SAM/llm_module/llm_pipeline.py:186-191](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L186-L191):

```python
if is_tts_message and response_content:
    await send_tts(
        message,
        response_content[0],
        reply_target=sent_message
    )
```

**Sources:** [SAM/tools/text_to_speech/tts_message_helpers.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/tts_message_helpers.py), [SAM/llm_module/llm_pipeline.py:186-191](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py#L186-L191)

### Discord File Attachment

The system supports multiple interaction contexts through the `send_tts()` function.

### send_tts Delivery Logic

```mermaid
graph TB
    SendTTS["send_tts(interaction_or_message, text, reply_target)"]
    
    GenerateTTS["text_to_speech(text_filtered)"]
    
    CheckContext{"Check Object Type"}
    
    HasFollowup{"Has followup attribute?"}
    
    ReplyTarget{"reply_target provided?"}
    
    ReplyMethod["reply_target.reply()<br/>discord.File(tts_file)"]
    
    FollowupMethod["interaction.followup.send()<br/>discord.File(tts_file)"]
    
    ChannelMethod["message.channel.send()<br/>discord.File(tts_file)"]
    
    Cleanup["os.remove(tts_file)"]
    
    SendTTS --> GenerateTTS
    GenerateTTS --> CheckContext
    
    CheckContext --> ReplyTarget
    
    ReplyTarget -->|"Yes"| ReplyMethod
    ReplyTarget -->|"No"| HasFollowup
    
    HasFollowup -->|"Yes"| FollowupMethod
    HasFollowup -->|"No"| ChannelMethod
    
    ReplyMethod --> Cleanup
    FollowupMethod --> Cleanup
    ChannelMethod --> Cleanup
```

**Delivery Patterns:**

| Context | Method | Use Case |
|---------|--------|----------|
| Reply to message | `reply_target.reply(file=...)` | TTS in response to specific message |
| Slash command | `interaction.followup.send(file=...)` | `/tts` command response |
| Regular message | `message.channel.send(file=...)` | Inline `(tts)` trigger |

**Sources:** [SAM/tools/text_to_speech/tts_message_helpers.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/tts_message_helpers.py)

### File Lifecycle

All generated audio files follow this lifecycle:

1. **Generation:** File written to working directory as `{clean_text(file_name)}.mp3`
2. **Delivery:** Attached to Discord message via `discord.File(tts_file)`
3. **Cleanup:** Immediate deletion via `os.remove(tts_file)` after sending

**Cleanup Locations:**
- `/tts` command: [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L36)
- `send_tts()` helper: `tts_message_helpers.py`

**Sources:** [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L36), [SAM/tools/text_to_speech/tts_message_helpers.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/tts_message_helpers.py)

---

## Configuration Requirements

### Environment Variables

| Variable | Purpose | Required |
|----------|---------|----------|
| `ELEVENLABS_API_KEY` | ElevenLabs API authentication | Yes |
| `ELEVENLABS_VOICE_ID` | Voice profile identifier | Yes |

**Configuration Loading:**
- Loaded via `dotenv.load_dotenv()`
- Retrieved via `os.getenv()`

**Sources:** [SAM/tools/text_to_speech/elevenlabs_voice.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/elevenlabs_voice.py)

---

## Usage Examples

### Inline Trigger Example

**User Input:**
```
"What's the weather like? (tts)"
```

**Processing Flow:**
1. `message_is_tts()` detects `(tts)` keyword
2. Returns `(True, "What's the weather like?")`
3. Bot generates response text
4. `send_tts()` filters asterisks from response
5. `text_to_speech()` generates audio
6. Audio file attached to reply
7. File deleted after sending

**Sources:** [SAM/tools/text_to_speech/tts_message_helpers.py:12-39](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/text_to_speech/tts_message_helpers.py#L12-L39)

### Slash Command Example

**Command:**
```
/tts text:"Hello, this is a test of the text to speech system."
```

**Processing Flow:**
1. Interaction deferred to prevent timeout
2. `text_to_speech()` called directly with input text
3. File name sanitized to `"Hello_this_is.mp3"`
4. Audio generated and saved
5. File sent via `interaction.followup.send()`
6. File deleted immediately after

**Sources:** [SAM/discord_functions/cogs/slash_commands/tts.py:19-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/cogs/slash_commands/tts.py#L19-L36)

---
