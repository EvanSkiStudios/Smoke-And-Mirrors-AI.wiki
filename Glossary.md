# Glossary

This document provides technical resources for developers working on the SAM codebase, including testing infrastructure, deprecated features, and historical implementations. This page serves as a reference for understanding the evolution of the codebase and maintaining test coverage.

For information about the current production implementation of core systems, see [[Core Architecture & Message Pipeline]], [[Discord Commands & Slash Commands]], and [[Emotion Module]]. For operational logging and debugging, see [[Utility Scripts & Rate Limiting]] and [[Interaction Log System]].

---

## Testing Infrastructure

SAM uses `pytest` as its primary testing framework. The test suite is currently limited but provides critical coverage for natural language processing components, particularly the weather request detection system.

### Test Framework Architecture

The testing infrastructure is organized around pytest's parametrized testing capabilities, enabling comprehensive coverage of edge cases with minimal code duplication.

**Test Framework Components**

```mermaid
graph TB
    subgraph "Testing Infrastructure"
        PytestRunner["pytest<br/>Test Runner"]
        
        subgraph "Weather Search Tests"
            TestFile["unit_test_weather_search.py"]
            TestFunc["test_is_weather_request"]
            Parametrize["@pytest.mark.parametrize"]
            
            Parametrize --> TestCases["Test Cases<br/>34 parametrized scenarios"]
            TestCases --> LocationTests["Location-based queries"]
            TestCases --> NonLocationTests["Non-location queries"]
            TestCases --> FalsePositives["False positive checks"]
        end
        
        subgraph "Test Target"
            WeatherDet["is_weather_request<br/>weather_search_determinator.py"]
        end
        
        PytestRunner --> TestFile
        TestFile --> Parametrize
        Parametrize --> TestFunc
        TestFunc --> WeatherDet
    end
    
    style TestFile fill:#f0f0f0,stroke:#333,stroke-width:2px
    style WeatherDet fill:#e0e0e0,stroke:#333,stroke-width:2px
```

**Sources:** [SAM/tools/weather_search/weather_determinator/unit_tests/unit_test_weather_search.py:1-37](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/unit_tests/unit_test_weather_search.py#L1-L37)

### Weather Request Detection Unit Tests

The weather search system includes comprehensive unit tests that validate the NLP-based detection of weather queries. The test suite uses pytest's parametrization feature to efficiently test multiple input scenarios.

**Test Coverage Matrix**

| Test Category | Example Input | Expected Result | Line Reference |
|---------------|---------------|-----------------|----------------|
| Direct weather + location | `"what is the weather in New York?"` | `True` | [9]() |
| Temperature query + location | `"how hot is it in Texas?"` | `True` | [11]() |
| Weather condition + location | `"is it cold in California?"` | `True` | [10]() |
| Weather WITHOUT location | `"what's the weather today?"` | `False` | [18]() |
| Future forecast WITHOUT location | `"will it snow this week?"` | `False` | [21]() |
| Non-weather statements | `"i like warm blankets"` | `False` | [26]() |
| False positive prevention | `"the temperature is pretty warm"` | `False` | [32]() |

**Sources:** [SAM/tools/weather_search/weather_determinator/unit_tests/unit_test_weather_search.py:7-34](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/unit_tests/unit_test_weather_search.py#L7-L34)

### Test Function Structure

The primary test function `test_is_weather_request` uses parametrized testing to validate the `is_weather_request` function from the weather determinator module:

```python
@pytest.mark.parametrize("text,expected", [
    # Test cases defined as tuples (input_text, expected_bool)
])
def test_is_weather_request(text, expected):
    assert is_weather_request(text, True) == expected
```

The second parameter `True` passed to `is_weather_request` enables verbose logging during test execution. This test structure validates that the NLP-based classifier correctly:

1. **Identifies weather requests with explicit locations** - Returns `True` for queries containing weather keywords and geographic entities
2. **Rejects weather requests without locations** - Returns `False` for weather queries lacking location context
3. **Filters non-weather content** - Returns `False` for statements containing weather-related vocabulary in non-query contexts

**Sources:** [SAM/tools/weather_search/weather_determinator/unit_tests/unit_test_weather_search.py:35-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/unit_tests/unit_test_weather_search.py#L35-L36)

### Running Tests

Execute the test suite using pytest from the SAM project root:

```bash
pytest SAM/tools/weather_search/weather_determinator/unit_tests/
```

For verbose output with detailed assertion information:

```bash
pytest -v SAM/tools/weather_search/weather_determinator/unit_tests/
```

**Sources:** [SAM/tools/weather_search/weather_determinator/unit_tests/unit_test_weather_search.py:1-4](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/unit_tests/unit_test_weather_search.py#L1-L4)

---

## Deprecated Features

SAM has undergone significant refactoring, resulting in obsolete implementations and disabled features. This section documents deprecated code for historical reference and to prevent reintroduction of replaced patterns.

### Obsolete Discord Bot Implementation

The file `SAM/~OBSOLETE/discord_bot.py` contains the original Discord bot implementation, superseded by the current modular architecture documented in [[Discord Commands & Slash Commands]].

**Deprecated vs. Current Architecture Comparison**

```mermaid
graph TB
    subgraph "Deprecated Implementation"
        OldBot["discord_bot.py<br/>MyBot class"]
        OldOnMessage["on_message<br/>Monolithic handler"]
        OldLLMChat["llm_chat<br/>Single async function"]
        OldSam["obsolete_SAM.py<br/>sam_create, sam_message"]
        
        OldBot --> OldOnMessage
        OldOnMessage --> OldLLMChat
        OldLLMChat --> OldSam
    end
    
    subgraph "Current Implementation"
        NewEntry["main.py<br/>Entry point"]
        BotFactory["bot_factory.py<br/>Bot construction"]
        RegisterEvents["register_events.py<br/>Event registration"]
        RouteMsg["route_message.py<br/>Message routing"]
        LLMPipeline["llm_pipeline.py<br/>llm_chat function"]
        
        NewEntry --> BotFactory
        BotFactory --> RegisterEvents
        RegisterEvents --> RouteMsg
        RouteMsg --> LLMPipeline
    end
    
    OldBot -.->|"Replaced by"| BotFactory
    OldOnMessage -.->|"Split into"| RegisterEvents
    OldOnMessage -.->|"Split into"| RouteMsg
    OldLLMChat -.->|"Refactored to"| LLMPipeline
```

**Sources:** [SAM/~OBSOLETE/discord_bot.py:1-289](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L1-L289)

### Key Differences from Current Implementation

**Configuration System**

The deprecated implementation used a custom `SimpleNamespace` wrapper for configuration:

```python
def ns(d: dict) -> SimpleNamespace:
    """Convert dict into a dot-accessible namespace (recursively)."""
    return SimpleNamespace(**{k: ns(v) if isinstance(v, dict) else v for k, v in d.items()})

CONFIG = ns(config_dict)
```

The current implementation uses direct environment variable access and centralized configuration objects. This deprecated pattern at [SAM/~OBSOLETE/discord_bot.py:40-56](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L40-L56) has been replaced by more maintainable configuration management.

**Sources:** [SAM/~OBSOLETE/discord_bot.py:40-56](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L40-L56)

**Bot Class Initialization**

The deprecated implementation defined a custom `MyBot` class extending `commands.Bot` with setup hooks for cog loading:

```python
class MyBot(commands.Bot):
    async def setup_hook(self):
        # Load cogs here
        cogs = [
            "discord_functions.cogs.bot_commands",
            "discord_functions.cogs.slash_commands.analyze",
            # ... additional cogs
        ]
```

This approach at [SAM/~OBSOLETE/discord_bot.py:64-86](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L64-L86) has been replaced by the `create_bot` function in the current `bot_factory` module, which provides cleaner separation of concerns.

**Sources:** [SAM/~OBSOLETE/discord_bot.py:64-92](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L64-L92)

**Message Handling Pipeline**

The deprecated `llm_chat` function at [SAM/~OBSOLETE/discord_bot.py:116-220](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L116-L220) implemented the complete message processing pipeline in a single monolithic async function. This has been decomposed into the modular pipeline documented in [[Discord Bot Initialization & Event Handling]]:

| Deprecated Component | Current Equivalent | Key Change |
|---------------------|-------------------|------------|
| `llm_chat` function | `llm_chat` in `llm_pipeline.py` | Decomposed into five distinct stages |
| Inline request classification | `classify_request` module | Extracted to separate concern |
| Inline response sending | `_send_response` function | Separated post-processing logic |
| Direct `sam_message` calls | `llm_generate_chat_response` | Replaced obsolete LLM interface |
| Inline message caching | `_post_process` function | Centralized cache and logging |

**Sources:** [SAM/~OBSOLETE/discord_bot.py:116-220](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L116-L220)

**Event Handler Registration**

The deprecated implementation used decorator-based event registration directly on the client instance:

```python
@client.event
async def on_ready():
    logger.info(f'We have logged in as {client.user}')

@client.event
async def on_message(message):
    # Message handling logic
```

This pattern at [SAM/~OBSOLETE/discord_bot.py:99-113](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L99-L113) and [SAM/~OBSOLETE/discord_bot.py:222-281](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L222-L281) has been replaced by the `register_events` function, which provides better modularity and testability.

**Sources:** [SAM/~OBSOLETE/discord_bot.py:99-113](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L99-L113), [SAM/~OBSOLETE/discord_bot.py:222-281](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L222-L281)

### Disabled Web Search Tool

The web search functionality has been disabled in the current implementation. References to `llm_internet_search` from the `tools.web_search.internet_tool` module appear in the deprecated code but are no longer active:

```python
from tools.web_search.internet_tool import llm_internet_search

# Later in llm_chat:
case "search":
    logger.warning(f"WEB Search")
    logger.info(message.content)
    response = await llm_internet_search(message_content)
```

The request classifier still recognizes "search" requests, but this routing is currently disabled. See [[LLM Pipeline Orchestration]] for the current classification system.

**Sources:** [SAM/~OBSOLETE/discord_bot.py:29](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L29), [SAM/~OBSOLETE/discord_bot.py:166-169](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L166-L169)

### Obsolete LLM Interface

The deprecated implementation referenced functions from `obsolete_SAM.py`:

```python
from obsolete_SAM import sam_create, sam_message

# Startup LLM
sam_create()

# Later usage:
response = await sam_message()
response = await sam_message(message_attachments=gathered_attachments)
```

These functions at [SAM/~OBSOLETE/discord_bot.py:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L13), [SAM/~OBSOLETE/discord_bot.py:95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L95), and [SAM/~OBSOLETE/discord_bot.py:157-172](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L157-L172) have been replaced by:

- `llm_generate_chat_response` for synchronous LLM calls (see [[LLM Generation & Prompt Construction]])
- `build_system_prompt` for prompt construction (see [[LLM Generation & Prompt Construction]])
- Direct Ollama client integration without intermediate wrapper functions

**Sources:** [SAM/~OBSOLETE/discord_bot.py:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L13), [SAM/~OBSOLETE/discord_bot.py:95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L95), [SAM/~OBSOLETE/discord_bot.py:157-172](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L157-L172)

### Cog System References

The deprecated code includes references to a cog-based command system:

```python
cogs = [
    "discord_functions.cogs.bot_commands",
    "discord_functions.cogs.slash_commands.analyze",
    "discord_functions.cogs.slash_commands.delete",
    "discord_functions.cogs.slash_commands.help",
    "discord_functions.cogs.slash_commands.neuralize",
    "discord_functions.cogs.slash_commands.parrot",
    "discord_functions.cogs.slash_commands.search",
    "discord_functions.cogs.slash_commands.status",
    "discord_functions.cogs.slash_commands.tts",
    "discord_functions.cogs.slash_commands.weather"
]
```

While some slash commands remain in the current implementation (see [[Discord Commands & Slash Commands]]), the cog loading architecture at [SAM/~OBSOLETE/discord_bot.py:67-80](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L67-L80) has been modified. Commands like `analyze`, `neuralize`, and `parrot` are no longer present in the active codebase.

**Sources:** [SAM/~OBSOLETE/discord_bot.py:67-80](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L67-L80)

### Deprecated Message Cache Structure

The obsolete implementation used a different message caching structure:

```python
from discord_module.discord_functions.discord_message_cache import (
    CachedBotMessage,
    message_history_cache,
    should_ignore_message,
)

# Later usage:
cached_msg = CachedBotMessage(client.user, full_response)
await message_history_cache(client, cached_msg)
```

The `CachedBotMessage` class and the async `message_history_cache` function at [SAM/~OBSOLETE/discord_bot.py:16-20](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L16-L20) and [SAM/~OBSOLETE/discord_bot.py:200-201](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L200-L201) have been replaced by the synchronous caching system documented in [[In-Memory Channel Cache]], which uses a simpler `channels_dict` with `deque` structures.

**Sources:** [SAM/~OBSOLETE/discord_bot.py:16-20](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L16-L20), [SAM/~OBSOLETE/discord_bot.py:200-201](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L200-L201)

---

## Migration Notes

When reviewing or migrating code from deprecated implementations:

1. **Configuration**: Replace `SimpleNamespace` patterns with direct environment variable access or centralized config objects
2. **Event Handling**: Use `register_events` function instead of `@client.event` decorators
3. **Message Processing**: Reference the modular pipeline in [[Core Architecture & Message Pipeline]] instead of monolithic handlers
4. **LLM Calls**: Use `llm_generate_chat_response` instead of `sam_message` wrapper functions
5. **Caching**: Implement synchronous cache updates using `channels_dict` instead of async `CachedBotMessage` objects

**Sources:** [SAM/~OBSOLETE/discord_bot.py:1-289](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/discord_bot.py#L1-L289)

---
