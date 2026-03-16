# Message Routing & Filtering

## Purpose and Scope

The message routing system is responsible for determining how incoming Discord messages are handled by SAM. It implements the central decision logic that directs messages to the appropriate handler: the LLM pipeline, command processors, or discards them as noise. This system acts as the gateway between Discord events and SAM's intelligence layer.

This document covers the `route_message` function and its decision tree. For information about message filtering criteria (whitelists, blacklists, etc.), see [[Message Routing & Filtering]]. For details about what happens after a message is routed to the LLM, see [[Discord Bot Initialization & Event Handling]].

**Sources:** [SAM/discord_module/message_router.py:1-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L1-L94)

---

## Message Routing Architecture

The message router is invoked by Discord event handlers whenever a message is received. It implements a sequential decision tree that evaluates multiple criteria to determine message disposition.

### System Context

```mermaid
graph LR
    EventHandler["on_message<br/>Event Handler"]
    Router["route_message()<br/>Message Router"]
    Filter["should_ignore_message()<br/>Message Filter"]
    Commands["process_commands()<br/>Command Handler"]
    LLMPipeline["llm_chat()<br/>LLM Pipeline"]
    Discard["Discard<br/>(no action)"]
    
    EventHandler --> Router
    Router --> Filter
    Filter -->|"pass"| Commands
    Filter -->|"fail"| Discard
    Commands --> Router
    Router -->|"DM"| LLMPipeline
    Router -->|"Reply to Bot"| LLMPipeline
    Router -->|"Bot Mention"| LLMPipeline
    Router -->|"Keyword Match"| LLMPipeline
    Router -->|"Command"| Discard
    Router -->|"Embed-only"| Discard
```

**Diagram: Message Router in System Context**

The router sits between the Discord event layer and SAM's intelligence layer, performing filtering and classification before invoking the LLM pipeline.

**Sources:** [SAM/discord_module/message_router.py:18-93](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L18-L93)

---

## Routing Decision Logic

The `route_message` function implements a five-stage decision process. Each stage is evaluated sequentially, and routing decisions are final (function returns immediately).

### Decision Flow

```mermaid
flowchart TD
    Start["route_message(bot, message)"]
    
    Stage1["Stage 1:<br/>should_ignore_message()"]
    Stage2["Stage 2:<br/>process_commands()"]
    Stage3["Stage 3:<br/>Check COMMAND_PREFIXES"]
    Stage4["Stage 4:<br/>Check empty embeds"]
    Stage5["Stage 5:<br/>Routing Decisions"]
    
    CheckDM{"isinstance(channel,<br/>DMChannel)?"}
    CheckReply{"message.reference<br/>and reply to bot?"}
    CheckMention{"bot.user.mentioned_in<br/>(message)?"}
    CheckKeyword{"is_keyword_trigger<br/>(content)?"}
    
    CallLLM["llm_chat(bot, message)"]
    Return["return<br/>(discard)"]
    
    Start --> Stage1
    Stage1 -->|"should ignore"| Return
    Stage1 -->|"pass"| Stage2
    Stage2 --> Stage3
    Stage3 -->|"is command"| Return
    Stage3 -->|"not command"| Stage4
    Stage4 -->|"embed-only"| Return
    Stage4 -->|"has content"| Stage5
    
    Stage5 --> CheckDM
    CheckDM -->|"yes"| CallLLM
    CheckDM -->|"no"| CheckReply
    
    CheckReply -->|"yes"| CallLLM
    CheckReply -->|"no"| CheckMention
    
    CheckMention -->|"yes"| CallLLM
    CheckMention -->|"no"| CheckKeyword
    
    CheckKeyword -->|"yes"| CallLLM
    CheckKeyword -->|"no"| Return
    
    CallLLM --> Return
```

**Diagram: route_message Decision Tree**

This flowchart shows the complete decision process. Each stage filters or routes messages, with early returns preventing further evaluation.

**Sources:** [SAM/discord_module/message_router.py:18-93](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L18-L93)

### Stage-by-Stage Breakdown

| Stage | Purpose | Action on Match | Line Reference |
|-------|---------|-----------------|----------------|
| **1. Global Ignore Check** | Apply whitelist/blacklist filters | Return (discard) | [27-28]() |
| **2. Command Processing** | Allow Discord.py command framework to handle commands | Continue | [33]() |
| **3. Command Prefix Check** | Detect SAM-specific command prefixes | Return (discard) | [36-37]() |
| **4. Empty Embed Filter** | Ignore embed-only messages with no text | Return (discard) | [42-44]() |
| **5. Routing Decisions** | Evaluate DM, reply, mention, keyword triggers | Call `llm_chat()` or discard | [49-93]() |

**Sources:** [SAM/discord_module/message_router.py:24-93](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L24-L93)

### Stage 1: Global Ignore Check

The router first delegates to `should_ignore_message()` which implements comprehensive filtering logic including bot message detection, slash command filtering, and channel whitelists/blacklists.

```python
if await should_ignore_message(bot, message):
    return
```

For complete filtering criteria, see [[Message Routing & Filtering]].

**Sources:** [SAM/discord_module/message_router.py:27-28](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L27-L28)

### Stage 2: Command Processing

The router allows Discord.py's command framework to process registered commands (e.g., slash commands) before making routing decisions.

```python
await bot.process_commands(message)
```

**Sources:** [SAM/discord_module/message_router.py:33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L33)

### Stage 3: Command Prefix Check

Messages starting with prefixes in `COMMAND_PREFIXES` are treated as commands and discarded from LLM routing. Currently, only `"$s "` is defined.

```python
COMMAND_PREFIXES = ["$s "]

if any(message.content.startswith(prefix) for prefix in COMMAND_PREFIXES):
    return
```

**Sources:** [SAM/discord_module/message_router.py:7](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L7), [SAM/discord_module/message_router.py:36-37](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L36-L37)

### Stage 4: Empty Embed Filter

Messages containing only embeds (no text content) are ignored. This prevents the bot from attempting to process rich media posts without meaningful text.

```python
if message.content == "" and len(message.embeds) != 0:
    # todo manage embeds
    return
```

**Sources:** [SAM/discord_module/message_router.py:42-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L42-L44)

### Stage 5: Routing Decisions

The final stage implements four routing criteria, evaluated in priority order. All four result in invoking `llm_chat()`.

**Sources:** [SAM/discord_module/message_router.py:48-93](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L48-L93)

---

## Routing Criteria

The router implements four hard routing rules that trigger LLM processing. These are evaluated sequentially with early returns.

### Routing Criteria Table

| Priority | Criterion | Condition | Implementation |
|----------|-----------|-----------|----------------|
| **1** | **Direct Message** | Message sent in DM channel | `isinstance(message.channel, discord.DMChannel)` |
| **2** | **Reply to Bot** | User replies to a message authored by SAM | `message.reference.resolved.author == bot.user` |
| **3** | **Bot Mention** | Message contains an @mention of SAM | `bot.user.mentioned_in(message)` |
| **4** | **Keyword Trigger** | Message contains the keyword "sam" | `is_keyword_trigger(message.clean_content)` |

**Sources:** [SAM/discord_module/message_router.py:48-93](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L48-L93)

### Criterion 1: Direct Messages

All messages sent in DM channels are routed to the LLM. This provides a private conversation channel with SAM.

```python
if isinstance(message.channel, discord.DMChannel):
    await llm_chat(bot, message)
    return
```

**Sources:** [SAM/discord_module/message_router.py:53-55](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L53-L55)

### Criterion 2: Reply to Bot

When a user replies to any message authored by SAM, the router invokes the LLM to maintain conversational context. The implementation handles both cached and uncached message references.

```python
if message.reference and message.type != discord.MessageType.thread_created:
    try:
        # Use resolved message if already provided
        referenced = message.reference.resolved

        # Fallback to API fetch if not cached
        if referenced is None:
            referenced = await message.channel.fetch_message(
                message.reference.message_id
            )

        if referenced and referenced.author == bot.user:
            await llm_chat(bot, message)
            return

    except discord.NotFound:
        return
```

**Key Details:**
- Excludes thread creation system messages (`discord.MessageType.thread_created`)
- Uses `message.reference.resolved` when available (cached)
- Falls back to `fetch_message()` API call if not cached
- Silently ignores `discord.NotFound` exceptions (deleted messages)

**Sources:** [SAM/discord_module/message_router.py:61-77](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L61-L77)

### Criterion 3: Bot Mention

Messages containing an @mention of SAM trigger LLM processing. This uses Discord.py's built-in mention detection.

```python
if bot.user.mentioned_in(message):
    await llm_chat(bot, message)
    return
```

**Sources:** [SAM/discord_module/message_router.py:82-84](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L82-L84)

### Criterion 4: Keyword Trigger

Messages containing the keyword "sam" (case-insensitive) trigger LLM processing, even without an explicit mention. This provides a more natural interaction pattern.

```python
message_content = message.clean_content

if is_keyword_trigger(message_content):
    await llm_chat(bot, message)
```

**Sources:** [SAM/discord_module/message_router.py:89-92](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L89-L92)

---

## Keyword Trigger System

The `is_keyword_trigger()` function implements pattern matching to detect the keyword "sam" in message text. It uses `message.clean_content` (mention-stripped content) to avoid false positives from @SAM mentions.

### Keyword Detection Logic

```mermaid
flowchart LR
    Input["message_content"]
    
    Check1["Regex: \bsam[\s,.?!]<br/>(case-insensitive)"]
    Check2["String ends with 'sam'<br/>(case-insensitive)"]
    
    Match["return True"]
    NoMatch["return False"]
    
    Input --> Check1
    Check1 -->|"match"| Match
    Check1 -->|"no match"| Check2
    Check2 -->|"match"| Match
    Check2 -->|"no match"| NoMatch
```

**Diagram: is_keyword_trigger() Decision Logic**

**Sources:** [SAM/discord_module/message_router.py:10-15](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L10-L15)

### Implementation Details

The function implements two detection patterns:

**Pattern 1: Word boundary + punctuation/whitespace**
```python
if re.search(r"\bsam[\s,.?!]", message_content, re.IGNORECASE):
    return True
```

This matches "sam" followed by whitespace or common punctuation, ensuring word boundary detection. Examples:
- "hey sam, how are you?" ✓
- "sam!" ✓
- "sam. tell me" ✓
- "samsung" ✗ (no word boundary)

**Pattern 2: String terminator**
```python
if message_content.lower().endswith("sam"):
    return True
```

This catches cases where "sam" appears at the end of the message with no trailing punctuation. Examples:
- "hey sam" ✓
- "are you there sam" ✓

**Sources:** [SAM/discord_module/message_router.py:10-15](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L10-L15)

### Keyword Pattern Examples

| Input Message | Pattern 1 Match | Pattern 2 Match | Result |
|--------------|-----------------|-----------------|--------|
| `"hey sam, how are you?"` | Yes (`r"\bsam[\s,.?!]"`) | No | ✓ Trigger |
| `"are you there sam"` | No | Yes (`.endswith("sam")`) | ✓ Trigger |
| `"sam!"` | Yes (`r"\bsam[\s,.?!]"`) | No | ✓ Trigger |
| `"samsung phone"` | No | No | ✗ No trigger |
| `"SAM"` | No | Yes (case-insensitive) | ✓ Trigger |
| `"sami"` | No | No | ✗ No trigger |

**Sources:** [SAM/discord_module/message_router.py:10-15](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L10-L15)

---

## Integration Points

### Upstream Dependencies

The message router depends on:

| Component | Purpose | Reference |
|-----------|---------|-----------|
| `should_ignore_message()` | Implements filtering logic | [[Message Routing & Filtering]] |
| Discord event handlers | Invokes `route_message()` | [[User-Facing Commands]] |

**Sources:** [SAM/discord_module/message_router.py:5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L5)

### Downstream Effects

The message router invokes:

| Component | Trigger Condition | Reference |
|-----------|-------------------|-----------|
| `llm_chat()` | Any routing criterion matched | [[Discord Bot Initialization & Event Handling]] |
| `bot.process_commands()` | All messages (before routing) | [[Discord Commands & Slash Commands]] |

**Sources:** [SAM/discord_module/message_router.py:4](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L4), [SAM/discord_module/message_router.py:33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L33)

---

## Code Entity Map

This diagram maps natural language concepts to concrete code entities in the routing system.

```mermaid
graph TB
    subgraph "Code Functions"
        RouteFn["route_message(bot, message)<br/>SAM/discord_module/message_router.py:18"]
        KeywordFn["is_keyword_trigger(content)<br/>SAM/discord_module/message_router.py:10"]
        IgnoreFn["should_ignore_message(bot, message)<br/>SAM/discord_module/message_filters.py"]
        LLMFn["llm_chat(bot, message)<br/>SAM/llm_module/llm_pipeline.py"]
    end
    
    subgraph "Constants"
        Prefixes["COMMAND_PREFIXES = ['$s ']<br/>message_router.py:7"]
    end
    
    subgraph "Discord API"
        DMChannel["discord.DMChannel"]
        MessageRef["message.reference"]
        MentionedIn["bot.user.mentioned_in()"]
        CleanContent["message.clean_content"]
    end
    
    subgraph "Decision Points"
        D1["Stage 1: Global Filter"]
        D2["Stage 2: Commands"]
        D3["Stage 3: Prefix Check"]
        D4["Stage 4: Embeds"]
        D5["Stage 5: Routing"]
    end
    
    RouteFn --> D1
    D1 --> IgnoreFn
    D1 --> D2
    D2 --> D3
    D3 --> Prefixes
    D3 --> D4
    D4 --> D5
    
    D5 --> DMChannel
    D5 --> MessageRef
    D5 --> MentionedIn
    D5 --> KeywordFn
    
    KeywordFn --> CleanContent
    
    D5 --> LLMFn
```

**Diagram: Code Entity Mapping for Message Routing**

This diagram shows how natural language concepts (stages, decisions) map to concrete functions, classes, and constants in the codebase.

**Sources:** [SAM/discord_module/message_router.py:1-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L1-L94)

---

---

This document describes the message filtering system that determines which Discord messages should be ignored by SAM before they reach the LLM pipeline. The filtering logic acts as a gatekeeper, preventing unwanted or irrelevant messages from consuming resources or triggering unintended responses.

For information about how messages are routed after passing filters, see [[Message Routing & Filtering]]. For details about the LLM pipeline that processes filtered messages, see [[Discord Bot Initialization & Event Handling]].

## Purpose and Scope

The message filtering system implements a series of checks to exclude messages based on:
- Channel/thread whitelists (guild-specific restrictions)
- Bot blacklists (excluding specific bot accounts)
- Message type restrictions (slash commands, system messages)
- Content requirements (empty messages)
- Special cases (slash command replies, @everyone mentions, self-messages)

All filtering logic resides in [SAM/discord_module/message_filters.py:1-78](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L1-L78) and is invoked by the message router via [SAM/discord_module/message_router.py:27-28](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L27-L28).

## Filter Architecture Overview

The filtering system follows a two-stage architecture:

**Diagram: Message Filtering Architecture**

```mermaid
graph TB
    subgraph "Message Router Layer"
        route_message["route_message()<br/>(message_router.py)"]
    end
    
    subgraph "Filter Layer"
        should_ignore["should_ignore_message()<br/>Primary Filter Function"]
        slash_reply["message_is_slash_reply()<br/>Slash Command Detection"]
    end
    
    subgraph "Configuration"
        config_dict["config_dict<br/>Environment Variables"]
        CONFIG["CONFIG<br/>SimpleNamespace"]
        bots_blacklist["bots_blacklist: list[int]"]
        channels_whitelist["channels_whitelist: list[int]"]
        
        config_dict --> CONFIG
        CONFIG --> bots_blacklist
        CONFIG --> channels_whitelist
    end
    
    route_message --> should_ignore
    should_ignore --> slash_reply
    should_ignore --> bots_blacklist
    should_ignore --> channels_whitelist
    
    should_ignore -->|True| Ignore["Message Ignored"]
    should_ignore -->|False| Process["Continue to Route Logic"]
```

Sources: [SAM/discord_module/message_filters.py:1-78](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L1-L78), [SAM/discord_module/message_router.py:1-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L1-L94)

The `should_ignore_message` function at [SAM/discord_module/message_filters.py:35-56](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L35-L56) is called early in the routing pipeline at [SAM/discord_module/message_router.py:27-28](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L27-L28) before any other processing occurs. If this function returns `True`, the message is immediately discarded.

## Configuration System

The filtering system uses environment variables to configure whitelists and blacklists, loaded via `dotenv` and structured using `SimpleNamespace` for dot-notation access.

**Configuration Structure:**

| Configuration Key | Environment Variable | Purpose |
|------------------|---------------------|---------|
| `CONFIG.THREADS_ALLOW.GMCD_CHANNEL_ID` | `GMCD_CHANNEL_ID` | Whitelisted guild channel ID |
| `CONFIG.THREADS_ALLOW.TEST_THREAD_ID` | `TEST_THREAD_ID` | Whitelisted test thread ID |
| `CONFIG.BOTS.SCUNGEONMASTER` | `BOT_ID_SCUNGE` | Blacklisted bot account |
| `CONFIG.BOTS.FOOTNOTE` | `BOT_ID_FOOTNOTE` | Blacklisted bot account |

The configuration is initialized at [SAM/discord_module/message_filters.py:20-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L20-L32):

```python
config_dict = {
    "THREADS_ALLOW": {
        "GMCD_CHANNEL_ID": os.getenv("GMCD_CHANNEL_ID"),
        "TEST_THREAD_ID": os.getenv("TEST_THREAD_ID")
    },
    "BOTS": {
        "SCUNGEONMASTER": os.getenv("BOT_ID_SCUNGE"),
        "FOOTNOTE": os.getenv("BOT_ID_FOOTNOTE")
    }
}
```

The `ns` helper function at [SAM/discord_module/message_filters.py:12-14](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L12-L14) recursively converts the dictionary into a `SimpleNamespace`, enabling dot-notation access like `CONFIG.BOTS.SCUNGEONMASTER`.

Sources: [SAM/discord_module/message_filters.py:12-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L12-L32)

## Filter Criteria

**Diagram: Filter Decision Flow**

```mermaid
flowchart TD
    Start["should_ignore_message(client, message)"] --> CheckGuild{"message.guild<br/>is not None?"}
    
    CheckGuild -->|Yes| CheckWhitelist{"message.channel.id<br/>in channels_whitelist?"}
    CheckGuild -->|No| CheckEmpty
    
    CheckWhitelist -->|No| ReturnTrue1["return True<br/>(Not in whitelist)"]
    CheckWhitelist -->|Yes| CheckEmpty
    
    CheckEmpty{"message.content == ''<br/>AND<br/>len(message.embeds) == 0?"}
    CheckEmpty -->|Yes| ReturnTrue2["return True<br/>(Empty message)"]
    CheckEmpty -->|No| CheckSlashReply
    
    CheckSlashReply["await message_is_slash_reply(message)"]
    CheckSlashReply -->|True| ReturnTrue3["return True<br/>(Slash command reply)"]
    CheckSlashReply -->|False| CheckBotBlacklist
    
    CheckBotBlacklist{"message.author<br/>in bots_blacklist?"}
    CheckBotBlacklist -->|Yes| ReturnTrue4["return True<br/>(Blacklisted bot)"]
    CheckBotBlacklist -->|No| CheckChatCommand
    
    CheckChatCommand{"message.type ==<br/>MessageType.chat_input_command?"}
    CheckChatCommand -->|Yes| ReturnTrue5["return True<br/>(Slash command)"]
    CheckChatCommand -->|No| CheckEveryone
    
    CheckEveryone{"message.mention_everyone?"}
    CheckEveryone -->|Yes| ReturnTrue6["return True<br/>(@everyone mention)"]
    CheckEveryone -->|No| CheckSelf
    
    CheckSelf{"message.author ==<br/>client.user?"}
    CheckSelf -->|Yes| ReturnTrue7["return True<br/>(Self message)"]
    CheckSelf -->|No| ReturnFalse["return False<br/>(Process message)"]
```

Sources: [SAM/discord_module/message_filters.py:35-56](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L35-L56)

### Channel Whitelist Filter

At [SAM/discord_module/message_filters.py:36-38](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L36-L38), guild messages are checked against a whitelist:

```python
if message.guild is not None:
    if message.channel.id not in channels_whitelist:
        return True
```

This restriction only applies to guild (server) channels. Direct messages bypass this check. The whitelist is constructed from environment variables at [SAM/discord_module/message_filters.py:32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L32):

```python
channels_whitelist = [int(t) for t in CONFIG.THREADS_ALLOW.__dict__.values()]
```

### Empty Message Filter

At [SAM/discord_module/message_filters.py:40-42](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L40-L42), messages with no content and no embeds are filtered:

```python
if message.content == "" and len(message.embeds) == 0:
    # ignores empty messages
    return True
```

Note that the message router also implements a separate check for embed-only messages at [SAM/discord_module/message_router.py:42-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L42-L44), which are handled differently (allowed to pass filters but not processed by LLM).

### Slash Command Reply Filter

At [SAM/discord_module/message_filters.py:44-45](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L44-L45), the system checks if a message is a reply to a slash command response:

```python
if await message_is_slash_reply(message):
    return True
```

This filter prevents SAM from responding to users who are replying to slash command outputs. The implementation details are covered in the next section.

### Bot Blacklist Filter

At [SAM/discord_module/message_filters.py:46-47](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L46-L47), messages from blacklisted bot accounts are filtered:

```python
if message.author in bots_blacklist:
    return True
```

The blacklist is populated from environment variables at [SAM/discord_module/message_filters.py:31](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L31):

```python
bots_blacklist = [int(b) for b in CONFIG.BOTS.__dict__.values()]
```

This prevents SAM from responding to or being influenced by specific bot accounts, reducing the risk of bot loops or unwanted interactions.

### Chat Input Command Filter

At [SAM/discord_module/message_filters.py:48-50](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L48-L50), slash command invocations are filtered:

```python
if message.type == discord.MessageType.chat_input_command:
    # slash command messages
    return True
```

This prevents the slash command invocation messages themselves from being processed by the LLM. Note that slash commands are still executed via [SAM/discord_module/message_router.py:33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L33) before this filter check in the routing logic.

### @everyone Mention Filter

At [SAM/discord_module/message_filters.py:51-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L51-L52), messages with @everyone or @here mentions are filtered:

```python
if message.mention_everyone:
    return True
```

This prevents SAM from responding to broadcast messages, reducing noise and potential spam scenarios.

### Self-Message Filter

At [SAM/discord_module/message_filters.py:53-54](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L53-L54), messages from SAM itself are filtered:

```python
if message.author == client.user:
    return True
```

This is a critical bot loop prevention mechanism. Even though the LLM pipeline has its own bot loop prevention at [SAM/llm_module/llm_pipeline.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_pipeline.py) (as referenced in the System Architecture diagrams), filtering at this early stage prevents unnecessary processing.

Sources: [SAM/discord_module/message_filters.py:35-56](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L35-L56)

## Slash Command Reply Detection

The `message_is_slash_reply` function at [SAM/discord_module/message_filters.py:59-77](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L59-L77) implements sophisticated detection of replies to slash command responses.

**Diagram: Slash Command Reply Detection Flow**

```mermaid
flowchart TD
    Start["message_is_slash_reply(message)"] --> CheckType{"message.type ==<br/>MessageType.reply<br/>AND<br/>message.reference exists?"}
    
    CheckType -->|No| ReturnFalse1["return False"]
    CheckType -->|Yes| FetchRef["referenced = await<br/>message.channel.fetch_message<br/>(message.reference.message_id)"]
    
    FetchRef -->|NotFound| CatchNotFound["except discord.NotFound:<br/>referenced = None"]
    FetchRef -->|Forbidden| CatchForbidden["except discord.Forbidden:<br/>referenced = None"]
    FetchRef -->|HTTPException| CatchHTTP["except discord.HTTPException:<br/>referenced = None"]
    FetchRef -->|Success| CheckNull
    
    CatchNotFound --> CheckNull
    CatchForbidden --> CheckNull
    CatchHTTP --> CheckNull
    
    CheckNull{"referenced<br/>is None?"}
    CheckNull -->|Yes| ReturnFalse2["return False"]
    CheckNull -->|No| CheckMetadata
    
    CheckMetadata{"referenced.interaction_metadata<br/>is not None?"}
    CheckMetadata -->|Yes| ReturnTrue["return True<br/>(Reply to slash command)"]
    CheckMetadata -->|No| ReturnFalse3["return False"]
```

Sources: [SAM/discord_module/message_filters.py:59-77](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L59-L77)

### Implementation Details

The detection process follows these steps:

1. **Type Check** ([SAM/discord_module/message_filters.py:60-61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L60-L61)): Verify the message is a reply type with a reference
   
2. **Reference Fetching** ([SAM/discord_module/message_filters.py:61-68](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L61-L68)): Attempt to fetch the referenced message with comprehensive error handling for:
   - `discord.NotFound`: Referenced message was deleted
   - `discord.Forbidden`: Bot lacks permissions to access the message
   - `discord.HTTPException`: Network or API errors

3. **Metadata Inspection** ([SAM/discord_module/message_filters.py:73-75](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L73-L75)): Check if the referenced message has `interaction_metadata`, which indicates it was a slash command response

This approach is more robust than checking message content patterns, as it relies on Discord's native metadata for slash command interactions.

## Integration with Message Router

The filtering system integrates with the message router as the first check in the routing pipeline:

**Diagram: Filter and Router Integration**

```mermaid
sequenceDiagram
    participant Discord
    participant route_message
    participant should_ignore_message
    participant bot.process_commands
    participant llm_chat
    
    Discord->>route_message: on_message event
    route_message->>should_ignore_message: Check filters
    
    alt Message should be ignored
        should_ignore_message-->>route_message: True
        route_message-->>Discord: Stop processing
    else Message passes filters
        should_ignore_message-->>route_message: False
        route_message->>bot.process_commands: Process slash commands
        
        alt Is command prefix ($s)
            bot.process_commands-->>route_message: Command handled
            route_message-->>Discord: Stop processing
        else Not a command
            bot.process_commands-->>route_message: Not a command
            
            alt Is DM / Mention / Reply / Keyword
                route_message->>llm_chat: Route to LLM pipeline
                llm_chat-->>Discord: Generate response
            else No routing match
                route_message-->>Discord: Ignore message
            end
        end
    end
```

Sources: [SAM/discord_module/message_router.py:18-93](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L18-L93), [SAM/discord_module/message_filters.py:35-56](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_filters.py#L35-L56)

The filter check occurs at [SAM/discord_module/message_router.py:27-28](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L27-L28):

```python
if await should_ignore_message(bot, message):
    return
```

This positioning ensures:
1. **Early termination**: Filtered messages stop processing immediately, preventing resource waste
2. **Command precedence**: Slash commands at [SAM/discord_module/message_router.py:33](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L33) are processed even if they would otherwise be filtered (though command invocations themselves are filtered)
3. **Consistent behavior**: All routing decisions happen after filtering, ensuring consistent message handling

The filter system works in conjunction with the routing logic at [SAM/discord_module/message_router.py:50-92](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L50-L92), which implements additional routing rules for DMs, mentions, replies, and keyword triggers. These routing rules only apply to messages that have already passed the filter stage.

Sources: [SAM/discord_module/message_router.py:18-93](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/message_router.py#L18-L93)

---
