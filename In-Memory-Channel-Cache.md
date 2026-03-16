# In-Memory Channel Cache

The Message History Cache is an in-memory storage system that maintains recent conversation history for each Discord channel. It provides fast access to the last 40 messages per channel, enabling the LLM to maintain conversational context without repeatedly querying Discord's API. The cache uses circular buffers (deques) that automatically evict oldest messages when capacity is reached.

For information about how messages are collected to populate the cache, see [[Vision & Image Processing]]. For details on message normalization before caching, see [[Historical Message Collection & Processing]]. For how the LLM Pipeline consumes cached history, see [[Discord Bot Initialization & Event Handling]].

## Cache Architecture

The cache is implemented as a global dictionary mapping channel IDs to fixed-size deques. This design provides O(1) access to any channel's history and automatic FIFO eviction when the cache fills.

### Core Data Structure

```mermaid
graph TD
    subgraph Global["Global Memory (message_history.py)"]
        ChannelsDict["channels_dict = {}<br/>Global dictionary"]
        MaxSize["MAX_CACHE_SIZE = 40<br/>Constant"]
    end
    
    subgraph CacheStructure["Per-Channel Cache Structure"]
        ChID1["Channel ID: 123456"]
        ChID2["Channel ID: 789012"]
        ChIDN["Channel ID: N"]
        
        Deque1["deque(maxlen=40)<br/>[msg1, msg2, ..., msg40]"]
        Deque2["deque(maxlen=40)<br/>[msg1, msg2, ..., msg40]"]
        DequeN["deque(maxlen=40)<br/>[msg1, msg2, ..., msg40]"]
    end
    
    subgraph MessageFormat["Message Dictionary Format"]
        Role["'role': 'user' | 'assistant'"]
        Content["'content': 'message text'"]
    end
    
    ChannelsDict -->|"maps to"| ChID1
    ChannelsDict -->|"maps to"| ChID2
    ChannelsDict -->|"maps to"| ChIDN
    
    ChID1 --> Deque1
    ChID2 --> Deque2
    ChIDN --> DequeN
    
    Deque1 -->|"contains"| MessageFormat
    
    MaxSize -.->|"constrains"| Deque1
    MaxSize -.->|"constrains"| Deque2
    MaxSize -.->|"constrains"| DequeN
```

**Figure 1: Cache Data Structure Hierarchy**

The `channels_dict` variable at [SAM/memory_module/message_history.py:9](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L9) serves as the top-level registry. Each channel's cache is a `deque` with `maxlen=MAX_CACHE_SIZE` (40), created via the `collections.deque` constructor at [SAM/memory_module/message_history.py:22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L22).

**Sources:** [SAM/memory_module/message_history.py:1-46](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L1-L46)

### Cache Storage Specifications

| Property | Value | Location | Description |
|----------|-------|----------|-------------|
| **Global Variable** | `channels_dict` | [message_history.py:9](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/message_history.py#L9) | Dictionary storing all channel caches |
| **Maximum Size** | `MAX_CACHE_SIZE = 40` | [message_history.py:10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/message_history.py#L10) | Maximum messages per channel |
| **Data Structure** | `deque(maxlen=40)` | [message_history.py:22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/message_history.py#L22) | Circular buffer with automatic eviction |
| **Message Format** | `{'role': str, 'content': str}` | Normalized by `process_message` | Standard LLM message format |
| **Scope** | Per-channel | [message_history.py:14-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/message_history.py#L14-L23) | Independent cache per Discord channel |

**Sources:** [SAM/memory_module/message_history.py:9-10, 22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py:9-10, 22)

## Cache Access Functions

The cache provides three primary functions for initialization, access, and management. These functions form the public API for interacting with cached message history.

### Function Reference

```mermaid
graph LR
    subgraph PublicAPI["Public Cache API"]
        GetMsgCache["get_channel_message_cache()<br/>async function"]
        ClearCache["clear_channel_cache()<br/>function"]
    end
    
    subgraph InternalAPI["Internal Helper"]
        GetCache["get_channel_cache()<br/>function"]
    end
    
    subgraph ExternalDeps["External Dependencies"]
        GatherPast["gather_past_messages()<br/>from collect_previous_messages"]
        DiscordAPI["Discord Message History API"]
    end
    
    subgraph DataStore["Data Store"]
        ChannelsDict["channels_dict<br/>global dictionary"]
    end
    
    GetMsgCache -->|"calls"| GetCache
    GetCache -->|"reads/writes"| ChannelsDict
    ClearCache -->|"modifies"| ChannelsDict
    
    GetMsgCache -->|"cache empty?"| GatherPast
    GatherPast -->|"fetches from"| DiscordAPI
    GatherPast -->|"returns"| GetMsgCache
    GetMsgCache -->|"extends"| ChannelsDict
```

**Figure 2: Cache Function Interaction Map**

**Sources:** [SAM/memory_module/message_history.py:14-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L14-L44)

### get_channel_message_cache()

The primary entry point for retrieving conversation history. This async function returns cached messages or populates the cache if empty.

**Function Signature:**
```python
async def get_channel_message_cache(bot, message, amount=20) -> list
```

**Parameters:**
- `bot`: Discord bot instance for API access
- `message`: Discord message object providing channel context
- `amount`: Number of past messages to fetch if cache is empty (default: 20)

**Behavior Flow:**

```mermaid
flowchart TD
    Start["get_channel_message_cache() called"]
    GetName["Extract channel name<br/>(line 27-30)"]
    LogStart["Log: 'Getting Cache for {channel_name}'<br/>(line 32)"]
    GetCache["Call get_channel_cache(channel_id)<br/>(line 34)"]
    CheckEmpty{"Cache empty?<br/>(line 37)"}
    LogEmpty["Log: 'Channel Cache Empty, generating...'<br/>(line 38)"]
    Gather["await gather_past_messages(bot, message, amount)<br/>(line 39)"]
    Extend["channel_message_cache.extend(past_messages)<br/>(line 41)"]
    LogComplete["Log: 'Channel Cache Complete, Gathered {len} Messages'<br/>(line 43)"]
    Return["return channel_message_cache<br/>(line 44)"]
    
    Start --> GetName
    GetName --> LogStart
    LogStart --> GetCache
    GetCache --> CheckEmpty
    CheckEmpty -->|"Yes (len == 0)"| LogEmpty
    LogEmpty --> Gather
    Gather --> Extend
    CheckEmpty -->|"No"| LogComplete
    Extend --> LogComplete
    LogComplete --> Return
```

**Figure 3: get_channel_message_cache() Execution Flow**

**Implementation Details:**
- Channel name extraction prioritizes `message.channel.name`, falls back to `message.author.name` for DMs [message_history.py:27-30](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/message_history.py#L27-L30)
- Cache population only occurs on first access (empty cache check at line 37)
- Uses `deque.extend()` to efficiently add multiple messages [message_history.py:41](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/message_history.py#L41)
- Logging provides visibility into cache hits/misses [message_history.py:32, 38, 43](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/message_history.py:32, 38, 43)

**Sources:** [SAM/memory_module/message_history.py:26-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L26-L44)

### get_channel_cache()

Internal helper function that ensures a deque exists for a given channel. This function implements lazy initialization.

**Function Signature:**
```python
def get_channel_cache(channel_id) -> list
```

**Behavior:**
1. Check if `channel_id` exists in `channels_dict` [message_history.py:21](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/message_history.py#L21)
2. If not, create new `deque(maxlen=MAX_CACHE_SIZE)` [message_history.py:22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/message_history.py#L22)
3. Return the deque reference [message_history.py:23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/message_history.py#L23)

This function guarantees that calling code always receives a valid deque, eliminating the need for null checks.

**Sources:** [SAM/memory_module/message_history.py:19-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L19-L23)

### clear_channel_cache()

Empties the cache for a specific channel, typically invoked by administrative commands.

**Function Signature:**
```python
def clear_channel_cache(channel_id)
```

**Behavior:**
- If `channel_id` exists in `channels_dict`, call `deque.clear()` [message_history.py:15-16](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/message_history.py#L15-L16)
- If channel doesn't exist, function silently returns (no-op)
- Next call to `get_channel_message_cache()` will repopulate from Discord history

**Use Case:** The `/neuralize` command uses this function to reset conversation context, forcing the system to fetch fresh history on the next interaction.

**Sources:** [SAM/memory_module/message_history.py:13-16](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L13-L16)

## Cache Lifecycle

The cache follows a lazy initialization pattern with automatic eviction. Understanding the lifecycle is critical for predicting cache behavior.

### Cache State Diagram

```mermaid
stateDiagram-v2
    [*] --> Nonexistent: Channel never accessed
    Nonexistent --> Empty: get_channel_cache() called
    Empty --> Populating: get_channel_message_cache() called
    Populating --> Full: gather_past_messages() completes
    Full --> Full: New messages added<br/>(oldest evicted if at maxlen)
    Full --> Empty: clear_channel_cache() called
    Empty --> Populating: get_channel_message_cache() called again
    Full --> [*]: Bot shutdown
```

**Figure 4: Cache State Transitions**

**Sources:** [SAM/memory_module/message_history.py:14-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L14-L44)

### Lifecycle Phases

| Phase | Description | Trigger | State |
|-------|-------------|---------|-------|
| **Nonexistent** | Channel not in `channels_dict` | - | No memory allocated |
| **Empty** | Deque created but contains no messages | First access via `get_channel_cache()` | `len(cache) == 0` |
| **Populating** | Fetching messages from Discord | `get_channel_message_cache()` on empty cache | Async operation in progress |
| **Full** | Cache contains up to 40 messages | Messages added via `extend()` or normal operation | `0 < len(cache) <= 40` |
| **Cleared** | Cache explicitly emptied | `/neuralize` command or `clear_channel_cache()` | Returns to Empty state |

**Sources:** [SAM/memory_module/message_history.py:14-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L14-L44)

## Integration Points

The Message History Cache integrates with multiple subsystems to provide conversation context.

### System Integration Map

```mermaid
graph TB
    subgraph CacheModule["message_history.py"]
        GetChannelMsgCache["get_channel_message_cache()"]
        ChannelsDictStore["channels_dict"]
        ClearCache["clear_channel_cache()"]
    end
    
    subgraph Consumers["Cache Consumers"]
        LLMPipeline["llm_chat()<br/>LLM Pipeline"]
        PromptBuilder["Prompt Construction<br/>(LLM Module)"]
    end
    
    subgraph Providers["Cache Providers"]
        GatherPast["gather_past_messages()<br/>collect_previous_messages.py"]
        ProcessMsg["process_message()<br/>message_processor.py"]
    end
    
    subgraph Commands["Command Interface"]
        NeuralizeCmd["/neuralize command<br/>(Discord Slash Commands)"]
    end
    
    subgraph Storage["Message Sources"]
        DiscordHistory["Discord Message History API"]
    end
    
    LLMPipeline -->|"retrieves context"| GetChannelMsgCache
    GetChannelMsgCache -->|"reads"| ChannelsDictStore
    GetChannelMsgCache -->|"if empty, calls"| GatherPast
    GatherPast -->|"fetches from"| DiscordHistory
    GatherPast -->|"normalizes via"| ProcessMsg
    ProcessMsg -->|"returns formatted messages"| GatherPast
    GatherPast -->|"populates"| ChannelsDictStore
    GetChannelMsgCache -->|"returns"| PromptBuilder
    
    NeuralizeCmd -->|"invokes"| ClearCache
    ClearCache -->|"empties"| ChannelsDictStore
```

**Figure 5: Cache Integration Architecture**

**Sources:** [SAM/memory_module/message_history.py:1-46](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L1-L46)

### Upstream Dependencies

The cache depends on the following modules:

| Module | Function | Purpose |
|--------|----------|---------|
| `memory_module.collect_previous_messages` | `gather_past_messages()` | Fetches and normalizes message history from Discord |
| `utility_scripts.system_logging` | `setup_logger()` | Provides structured logging for cache operations |
| `collections` | `deque` | Provides efficient circular buffer implementation |

**Sources:** [SAM/memory_module/message_history.py:1-4](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L1-L4)

### Downstream Consumers

The cache is consumed by:

| Consumer | Function | Usage Pattern |
|----------|----------|---------------|
| LLM Pipeline | `llm_chat()` | Retrieves conversation context before generating responses |
| Prompt Builder | Prompt construction logic | Formats cached messages into LLM prompt structure |
| Admin Commands | `/cache` command | Displays cache statistics and contents |

**Sources:** System architecture documentation and [SAM/memory_module/message_history.py:26-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L26-L44)

## Performance Characteristics

### Time Complexity

| Operation | Complexity | Location |
|-----------|------------|----------|
| Get cache for channel | O(1) | `channels_dict` dictionary lookup |
| Add message to cache | O(1) amortized | `deque.append()` or `deque.extend()` |
| Evict oldest message | O(1) | Automatic when `len > maxlen` |
| Clear cache | O(n) where n=cache size | `deque.clear()` |
| Iterate cache | O(n) where n=cache size | LLM prompt construction |

**Sources:** [SAM/memory_module/message_history.py:9-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L9-L23)

### Memory Usage

Each cache entry stores approximately:
- Role string: ~10 bytes
- Content string: variable (typically 100-500 bytes per message)
- Dict overhead: ~232 bytes per entry

**Maximum Memory Per Channel:** ~40 KB (40 messages × 1KB average)  
**Typical Active Channels:** 5-20  
**Total Cache Memory:** ~200 KB - 800 KB

The bounded cache size (40 messages × N channels) prevents unbounded memory growth.

**Sources:** [SAM/memory_module/message_history.py:10, 22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py:10, 22)

## Usage Examples

### Standard Usage Pattern

The typical usage pattern in the LLM pipeline:

```python
# From llm_pipeline.py (conceptual)
async def llm_chat(bot, message):
    # Retrieve cached conversation history
    message_history = await get_channel_message_cache(bot, message, amount=20)
    
    # Use history in prompt construction
    prompt = build_prompt(system_prompt, message_history, current_message)
    
    # Generate response with context
    response = await llm_generate_response(prompt)
```

**Sources:** [SAM/memory_module/message_history.py:26-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L26-L44)

### Cache Clearing Pattern

Administrative cache reset:

```python
# From slash command handler (conceptual)
@bot.tree.command(name="neuralize")
async def neuralize_command(interaction):
    channel_id = interaction.channel_id
    clear_channel_cache(channel_id)
    await interaction.response.send_message("Memory cleared!")
```

**Sources:** [SAM/memory_module/message_history.py:13-16](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py#L13-L16)

## Logging and Observability

The cache emits structured logs at three points:

| Log Point | Level | Message | Line |
|-----------|-------|---------|------|
| Cache retrieval start | INFO | `Getting Cache for {channel_name}` | 32 |
| Cache miss (empty) | INFO | `Channel Cache Empty, generating...` | 38 |
| Cache retrieval complete | INFO | `Channel Cache Complete, Gathered {len} Messages` | 43 |

These logs enable monitoring cache hit rates and debugging cache population issues.

**Logger Initialization:** [message_history.py:7](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/message_history.py#L7) - `logger = setup_logger(__name__)`

**Sources:** [SAM/memory_module/message_history.py:7, 32, 38, 43](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/memory_module/message_history.py:7, 32, 38, 43)

---
