# Memory & Conversation History

The Memory System provides conversational context to the LLM Pipeline by maintaining an in-memory cache of recent messages for each Discord channel. This system fetches historical messages from Discord when caches are empty, filters irrelevant content, and formats messages into a standardized structure with role assignments (user/assistant) for LLM consumption.

For information about how the memory system integrates with the LLM Pipeline, see [[Core Architecture & Message Pipeline]]. For details about message logging and persistence to disk, see [[Interaction Log System]].

## System Architecture

The Memory System consists of three primary components working together to provide conversational context:

**Memory System Component Architecture**

```mermaid
graph TB
    subgraph CacheLayer["Cache Layer"]
        channels_dict["channels_dict<br/>(global dict)"]
        deque1["channel_id → deque<br/>maxlen=40"]
        deque2["channel_id → deque<br/>maxlen=40"]
        deque3["channel_id → deque<br/>maxlen=40"]
        
        channels_dict --> deque1
        channels_dict --> deque2
        channels_dict --> deque3
    end
    
    subgraph EntryPoint["Entry Point"]
        get_channel_message_cache["get_channel_message_cache()"]
        get_channel_cache["get_channel_cache()"]
        clear_channel_cache["clear_channel_cache()"]
    end
    
    subgraph Collection["Message Collection"]
        gather_past_messages["gather_past_messages()"]
        skip_message["skip_message()"]
        bots_blacklist["bots_blacklist"]
        message_is_slash_reply["message_is_slash_reply()"]
    end
    
    subgraph Processing["Message Processing"]
        process_message["process_message()"]
        get_replied_to_author_name["get_replied_to_author_name()"]
    end
    
    get_channel_message_cache --> get_channel_cache
    get_channel_cache --> channels_dict
    
    get_channel_message_cache -->|"cache empty"| gather_past_messages
    gather_past_messages --> skip_message
    skip_message --> bots_blacklist
    skip_message --> message_is_slash_reply
    gather_past_messages --> process_message
    process_message --> get_replied_to_author_name
    
    process_message -->|"formatted messages"| channels_dict
    
    clear_channel_cache --> channels_dict
```

Sources: [SAM/memory_module/message_history.py:1-46](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L1-L46), [SAM/memory_module/collect_previous_messages.py:1-41](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/collect_previous_messages.py#L1-L41), [SAM/memory_module/process_message.py:1-49](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L1-L49)

## Message History Cache

The memory system uses `channels_dict`, a global dictionary that maps Discord channel IDs to `deque` objects containing up to 40 recent messages. This in-memory cache provides fast access to conversational context without repeatedly querying the Discord API.

### Cache Structure

| Component | Type | Purpose |
|-----------|------|---------|
| `channels_dict` | `dict` | Global dictionary mapping channel IDs to message caches |
| Cache Value | `deque(maxlen=40)` | Fixed-size queue holding up to 40 processed messages per channel |
| Cache Entry | `dict` | Formatted message with `role` and `content` fields |

The cache is defined at module level in [SAM/memory_module/message_history.py:9-10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L9-L10):

```python
channels_dict = {}
MAX_CACHE_SIZE = 40
```

### Cache Access Flow

**get_channel_message_cache Execution Flow**

```mermaid
flowchart TD
    Start["get_channel_message_cache(bot, message, amount=20)"]
    
    Start --> GetName["Determine channel_name<br/>channel.name or author.name"]
    GetName --> LogStart["logger.info('Getting Cache for {channel_name}')"]
    
    LogStart --> GetCache["get_channel_cache(message.channel.id)"]
    GetCache --> CheckEmpty{"len(channel_message_cache) == 0?"}
    
    CheckEmpty -->|"Yes"| LogEmpty["logger.info('Channel Cache Empty, generating...')"]
    CheckEmpty -->|"No"| LogComplete
    
    LogEmpty --> GatherPast["gather_past_messages(bot, message, amount)"]
    GatherPast --> Extend["channel_message_cache.extend(past_messages)"]
    Extend --> LogComplete["logger.info('Channel Cache Complete, Gathered {len} Messages')"]
    
    LogComplete --> Return["return channel_message_cache"]
```

Sources: [SAM/memory_module/message_history.py:26-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L26-L44)

The `get_channel_message_cache` function implements the following logic:

1. **Channel Identification**: Determines the channel name from `message.channel.name` for guild channels or `message.author.name` for DMs [SAM/memory_module/message_history.py:27-30](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L27-L30)

2. **Cache Retrieval**: Calls `get_channel_cache()` to retrieve or create the channel's deque [SAM/memory_module/message_history.py:34](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L34)

3. **Lazy Loading**: If the cache is empty, invokes `gather_past_messages()` to populate it from Discord history [SAM/memory_module/message_history.py:37-41](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L37-L41)

4. **Cache Return**: Returns the populated cache as a list [SAM/memory_module/message_history.py:44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L44)

### Cache Management Functions

The `get_channel_cache` function ensures a deque exists for each channel [SAM/memory_module/message_history.py:20-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L20-L23):

```python
def get_channel_cache(channel_id) -> list:
    if channel_id not in channels_dict:
        channels_dict[channel_id] = deque(maxlen=MAX_CACHE_SIZE)
    return channels_dict[channel_id]
```

The `clear_channel_cache` function allows cache invalidation for specific channels (used by the neuralize command) [SAM/memory_module/message_history.py:14-16](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L14-L16):

```python
def clear_channel_cache(channel_id):
    if channel_id in channels_dict:
        channels_dict[channel_id].clear()
```

Sources: [SAM/memory_module/message_history.py:14-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L14-L23)

## Collecting Past Messages

When a channel cache is empty, the system fetches historical messages from Discord using the `gather_past_messages` function. This function applies sophisticated filtering to exclude irrelevant messages before adding them to the cache.

### Message Collection Process

**gather_past_messages Workflow**

```mermaid
flowchart TD
    Start["gather_past_messages(bot, message, amount=20)"]
    
    Start --> InitChannel["channel = message.channel"]
    InitChannel --> InitList["messages = []"]
    
    InitList --> AsyncLoop["async for past_message in<br/>channel.history(limit=amount, before=message)"]
    
    AsyncLoop --> SkipCheck["skip_message(past_message)"]
    
    SkipCheck -->|"True (skip)"| AsyncLoop
    SkipCheck -->|"False (keep)"| ProcessMsg["process_message(bot, past_message)"]
    
    ProcessMsg --> AppendMsg["messages.append(processed_message)"]
    AppendMsg --> AsyncLoop
    
    AsyncLoop -->|"Complete"| Reverse["messages.reverse()"]
    Reverse --> Return["return messages"]
```

Sources: [SAM/memory_module/collect_previous_messages.py:26-40](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/collect_previous_messages.py#L26-L40)

The function [SAM/memory_module/collect_previous_messages.py:26-40](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/collect_previous_messages.py#L26-L40) performs the following operations:

1. **History Fetch**: Retrieves up to `amount` messages from Discord's API using `channel.history(limit=amount, before=message)`
2. **Filtering**: Applies `skip_message()` to each message to determine if it should be excluded
3. **Processing**: Formats valid messages using `process_message()`
4. **Reversal**: Reverses the message list to maintain chronological order (oldest first)

### Message Filtering Rules

The `skip_message` function implements four filtering rules to exclude irrelevant content:

**skip_message Decision Tree**

```mermaid
flowchart TD
    Start["skip_message(message)"]
    
    Start --> CheckBlacklist{"message.author in<br/>bots_blacklist?"}
    CheckBlacklist -->|"Yes"| Skip["return True<br/>(skip message)"]
    CheckBlacklist -->|"No"| CheckEmpty
    
    CheckEmpty{"message.content == ''<br/>and len(embeds) == 0?"}
    CheckEmpty -->|"Yes"| Skip
    CheckEmpty -->|"No"| CheckSlash
    
    CheckSlash{"message_is_slash_reply(message)?"}
    CheckSlash -->|"Yes"| Skip
    CheckSlash -->|"No"| CheckType
    
    CheckType{"message.type in<br/>{chat_input_command,<br/>thread_created}?"}
    CheckType -->|"Yes"| Skip
    CheckType -->|"No"| Keep["return False<br/>(keep message)"]
```

Sources: [SAM/memory_module/collect_previous_messages.py:8-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/collect_previous_messages.py#L8-L23)

#### Filter Rules

| Rule | Condition | Reason |
|------|-----------|--------|
| Blacklisted Bots | `message.author in bots_blacklist` | Excludes messages from specified bot accounts |
| Empty Content | `message.content == "" and len(message.embeds) == 0` | Ignores messages with no text or embeds |
| Slash Reply | `message_is_slash_reply(message)` | Excludes automated responses to slash commands |
| System Messages | `message.type in {chat_input_command, thread_created}` | Filters Discord system messages |

The implementation is in [SAM/memory_module/collect_previous_messages.py:8-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/collect_previous_messages.py#L8-L23):

```python
async def skip_message(message):
    if message.author in bots_blacklist:
        return True
    if message.content == "" and len(message.embeds) == 0:
        return True
    if await message_is_slash_reply(message):
        return True
    if message.type in {discord.MessageType.chat_input_command, discord.MessageType.thread_created}:
        return True
    return False
```

Sources: [SAM/memory_module/collect_previous_messages.py:8-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/collect_previous_messages.py#L8-L23)

## Message Processing

The `process_message` function transforms raw Discord message objects into a standardized format suitable for LLM consumption. Each processed message is a dictionary with two fields: `role` (either `"user"` or `"assistant"`) and `content` (formatted text).

### Message Format Structure

**process_message Output Formats**

```mermaid
flowchart TD
    Start["process_message(bot, message)"]
    
    Start --> ExtractData["author = message.author<br/>content = message.clean_content"]
    ExtractData --> RemoveTTS["Remove (tts) tag if not bot"]
    
    RemoveTTS --> CheckAuthor{"author.id == bot.user.id?"}
    
    CheckAuthor -->|"Yes"| BotMsg["{'role': 'assistant',<br/>'content': content}"]
    CheckAuthor -->|"No"| CheckReply
    
    CheckReply["get_replied_to_author_name(bot, message)"]
    CheckReply --> HasReply{"reply_target_author exists?"}
    
    HasReply -->|"Yes"| ReplyMsg["{'role': 'user',<br/>'content': '{author.name} ({display_name})<br/>(Replying to: {reply_target_author}): {content}'}"]
    
    HasReply -->|"No"| RegularMsg["{'role': 'user',<br/>'content': '{author.name} ({display_name}): {content}'}"]
    
    BotMsg --> Return["return message_dict"]
    ReplyMsg --> Return
    RegularMsg --> Return
```

Sources: [SAM/memory_module/process_message.py:26-48](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L26-L48)

### Message Types

The system generates three distinct message formats:

#### 1. Assistant Messages

For messages sent by the bot itself [SAM/memory_module/process_message.py:35-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L35-L36):

```python
{'role': 'assistant', 'content': content}
```

#### 2. Reply Messages

For user messages that are replies to other users [SAM/memory_module/process_message.py:42-45](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L42-L45):

```python
{
    'role': 'user',
    'content': f'{author.name} ({author.display_name}) (Replying to: {reply_target_author}): {content}'
}
```

This format includes context about who the user is replying to, helping the LLM understand conversation threads.

#### 3. Regular User Messages

For standard user messages [SAM/memory_module/process_message.py:48](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L48):

```python
{'role': 'user', 'content': f'{author.name} ({author.display_name}): {content}'}
```

### Content Preprocessing

Before formatting, the system performs two preprocessing steps:

1. **Clean Content Extraction**: Uses `message.clean_content` which automatically converts mentions, channels, and roles to readable text [SAM/memory_module/process_message.py:28](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L28)

2. **TTS Tag Removal**: Strips the `(tts)` tag from user messages using the regex pattern `r"\(tts\)"` [SAM/memory_module/process_message.py:5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L5) and [SAM/memory_module/process_message.py:31-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L31-L32):

```python
TTS_PATTERN = re.compile(r"\(tts\)", re.IGNORECASE)
content = TTS_PATTERN.sub("", content).strip()
```

### Reply Context Resolution

The `get_replied_to_author_name` function extracts the author name from replied-to messages [SAM/memory_module/process_message.py:8-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L8-L23):

**Reply Resolution Process**

```mermaid
flowchart TD
    Start["get_replied_to_author_name(bot, message)"]
    
    Start --> CheckRef{"message.reference<br/>is None?"}
    CheckRef -->|"Yes"| ReturnNone["return None"]
    
    CheckRef -->|"No"| GetResolved["referenced = message.reference.resolved"]
    GetResolved --> CheckResolved{"referenced<br/>is None?"}
    
    CheckResolved -->|"Yes"| FetchMsg["Try to fetch message via<br/>channel.fetch_message()"]
    CheckResolved -->|"No"| CheckBot
    
    FetchMsg --> HandleError{"Exception<br/>occurred?"}
    HandleError -->|"Yes"| ReturnNone
    HandleError -->|"No"| CheckBot
    
    CheckBot{"referenced.author.id<br/>== bot.user.id?"}
    CheckBot -->|"Yes"| ReturnNone
    CheckBot -->|"No"| ReturnAuthor["return referenced.author.name"]
```

Sources: [SAM/memory_module/process_message.py:8-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L8-L23)

Key behaviors:
- Returns `None` if the message is not a reply [SAM/memory_module/process_message.py:9-10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L9-L10)
- Attempts to fetch unresolved references from Discord API [SAM/memory_module/process_message.py:14-18](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L14-L18)
- Returns `None` if the reply target is the bot itself [SAM/memory_module/process_message.py:20-21](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L20-L21)
- Handles exceptions gracefully (NotFound, Forbidden, HTTPException) [SAM/memory_module/process_message.py:17-18](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L17-L18)

Sources: [SAM/memory_module/process_message.py:8-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L8-L23)

## Integration with LLM Pipeline

The Memory System provides context to the LLM Pipeline through a simple integration point. The LLM Pipeline calls `get_channel_message_cache()` to retrieve formatted message history, which is then incorporated into the system prompt.

**Memory System → LLM Pipeline Integration**

```mermaid
sequenceDiagram
    participant LP as LLM Pipeline
    participant MH as message_history
    participant GC as get_channel_cache
    participant CD as channels_dict
    participant GP as gather_past_messages
    participant DH as Discord History API
    participant PM as process_message

    LP->>MH: get_channel_message_cache(bot, message, amount=20)
    MH->>GC: get_channel_cache(channel_id)
    GC->>CD: Check if channel_id exists
    
    alt Cache exists
        CD-->>GC: Return existing deque
        GC-->>MH: Return cache
    else Cache empty
        CD-->>GC: Create new deque(maxlen=40)
        GC-->>MH: Return empty cache
        MH->>GP: gather_past_messages(bot, message, amount)
        GP->>DH: channel.history(limit=amount, before=message)
        DH-->>GP: Raw messages
        loop For each message
            GP->>PM: process_message(bot, message)
            PM-->>GP: Formatted message dict
        end
        GP-->>MH: List of formatted messages
        MH->>CD: cache.extend(past_messages)
    end
    
    MH-->>LP: Return message cache list
```

Sources: [SAM/memory_module/message_history.py:26-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L26-L44), [SAM/memory_module/collect_previous_messages.py:26-40](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/collect_previous_messages.py#L26-L40), [SAM/memory_module/process_message.py:26-48](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L26-L48)

The returned cache is a list of dictionaries, each containing:
- `role`: Either `"user"` or `"assistant"`
- `content`: Formatted message text with author information

This standardized format allows the LLM Pipeline to construct conversation history that the language model can interpret according to its chat template.

## Summary

The Memory System implements a three-layer architecture:

1. **Cache Layer**: `channels_dict` provides O(1) access to recent messages using `deque` structures with automatic eviction (maxlen=40)

2. **Collection Layer**: `gather_past_messages` fetches historical data from Discord, applying filters to exclude bot messages, empty content, slash command artifacts, and system messages

3. **Processing Layer**: `process_message` standardizes message format with role assignment and context preservation (reply threading, author identification)

This design ensures the LLM receives relevant conversational context while minimizing Discord API calls and memory usage. The deque-based cache automatically maintains a sliding window of the most recent 40 messages per channel, evicting oldest messages when the limit is exceeded.

Sources: [SAM/memory_module/message_history.py:1-46](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L1-L46), [SAM/memory_module/collect_previous_messages.py:1-41](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/collect_previous_messages.py#L1-L41), [SAM/memory_module/process_message.py:1-49](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/process_message.py#L1-L49)

---
