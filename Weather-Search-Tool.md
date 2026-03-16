# Weather Search Tool

## Purpose and Scope

The Weather Search Tool provides natural language weather query capabilities for SAM by integrating geocoding and weather forecast APIs with a two-phase LLM pipeline. This system detects weather-related requests, extracts location parameters, retrieves forecast data from external services, and generates conversational responses.

This page covers the overall architecture and integration of the weather search system. For detailed information on specific subsystems, see:
- Weather request detection and NLP analysis: [[Weather Search Tool]]
- Geocoding and Weather.gov API integration: [[Weather Search Tool]]
- Two-phase LLM processing pipeline: [[Weather Search Tool]]

## System Architecture

The Weather Search Tool implements a sophisticated two-phase LLM architecture that separates function calling from natural language generation. This design leverages specialized models for each task: a tool-capable model for structured data extraction and a reasoning model for conversational responses.

### Component Overview Diagram

```mermaid
graph TB
    subgraph "SAM/tools/weather_search/"
        EntryPoint["weather_tool.py<br/>weather_search()"]
        ToolWrapper["weather_tool.py<br/>get_the_weather()"]
        
        subgraph "weather_determinator/"
            Detector["weather_search_determinator.py<br/>is_weather_request()"]
            NLP["spaCy en_core_web_sm<br/>NLP Processing"]
        end
        
        API["weather_api.py<br/>get_weather()"]
        Geocode["weather_api.py<br/>geocode_city()"]
        Forecast["weather_api.py<br/>get_current_forecast()"]
    end
    
    subgraph "External Services"
        Nominatim["OpenStreetMap Nominatim<br/>Geocoding API"]
        WeatherGov["Weather.gov<br/>Forecast API"]
    end
    
    subgraph "LLM Models"
        ToolModel["huihui_ai/llama3.2-abliterate<br/>Tool Selection Model"]
        ChatModel["SAM-deepseek-r1<br/>Response Generation Model"]
    end
    
    EntryPoint -->|"Phase 1: Tool Selection"| ToolModel
    ToolModel -->|"Function Call"| ToolWrapper
    ToolWrapper --> API
    API --> Geocode
    API --> Forecast
    Geocode --> Nominatim
    Forecast --> WeatherGov
    
    EntryPoint -->|"Phase 2: NL Generation"| ChatModel
    
    Detector --> NLP
    
    style EntryPoint fill:#f9f9f9,stroke:#333,stroke-width:2px
    style ToolModel fill:#e0e0e0,stroke:#333,stroke-width:2px
    style ChatModel fill:#e0e0e0,stroke:#333,stroke-width:2px
```

**Sources:** [SAM/tools/weather_search/weather_tool.py:1-129](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L1-L129), [SAM/tools/weather_search/weather_api.py:1-92](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L1-L92), [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:1-98](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L1-L98)

## Primary Components

### Entry Point: `weather_search()`

The `weather_search()` function in [SAM/tools/weather_search/weather_tool.py:56-115](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L56-L115) serves as the main entry point for weather queries. It accepts a natural language message and returns a formatted response dictionary containing:

| Field | Type | Description |
|-------|------|-------------|
| `content` | `list[str]` | Response text split into Discord-compatible message chunks |
| `message` | `ChatResponse` | Complete Ollama response object from final generation phase |
| `prompt` | `str` | System prompt used for response generation |

**Sources:** [SAM/tools/weather_search/weather_tool.py:56-115](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L56-L115)

### Tool Function: `get_the_weather()`

The `get_the_weather()` function at [SAM/tools/weather_search/weather_tool.py:19-23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L19-L23) wraps the weather API integration. This function is registered in the `available_functions` dictionary [SAM/tools/weather_search/weather_tool.py:26-28](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L26-L28) and exposed to the tool-capable LLM during Phase 1.

Function signature:
```
get_the_weather(state: str, city: str = None) -> dict
```

**Sources:** [SAM/tools/weather_search/weather_tool.py:19-28](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L19-L28)

### Model Configuration

Two distinct models handle different phases of the pipeline:

| Model | Variable | Purpose | Temperature |
|-------|----------|---------|-------------|
| `huihui_ai/llama3.2-abliterate` | `tool_model` | Tool selection and parameter extraction | 0.2 (deterministic) |
| `SAM-deepseek-r1` | `chat_model` | Natural language response generation | 0.2 (deterministic) |

**Sources:** [SAM/tools/weather_search/weather_tool.py:15-16](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L15-L16)

## Two-Phase Processing Pipeline

### Phase 1: Tool Selection and Execution

The first phase uses the `tool_model` to determine whether to invoke `get_the_weather()` and extract location parameters from the user's message.

```mermaid
sequenceDiagram
    participant User as "User Message"
    participant WS as "weather_search()"
    participant LLM1 as "tool_model<br/>(Llama 3.2)"
    participant GTW as "get_the_weather()"
    participant API as "Weather API Module"
    
    User->>WS: "What's the weather in Columbus, Ohio?"
    WS->>LLM1: chat(model=tool_model, tools=[get_the_weather])
    LLM1->>LLM1: "Analyze message for tool calls"
    LLM1->>WS: "ChatResponse with tool_calls"
    
    WS->>WS: "Check response.message.tool_calls"
    WS->>GTW: "get_the_weather(state='Ohio', city='Columbus')"
    GTW->>API: "get_weather('Ohio', 'Columbus')"
    API->>API: "geocode_city() + get_current_forecast()"
    API-->>GTW: "{location, summary, details}"
    GTW-->>WS: "Weather data dict"
    
    WS->>WS: "Wrap in __TOOL_DATA__ markers"
```

The LLM analyzes the message at [SAM/tools/weather_search/weather_tool.py:60-67](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L60-L67) and generates function calls if applicable. The system then iterates through `response.message.tool_calls` [SAM/tools/weather_search/weather_tool.py:70-77](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L70-L77), invoking the corresponding function from `available_functions` and logging the arguments and output.

**Sources:** [SAM/tools/weather_search/weather_tool.py:56-84](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L56-L84)

### Phase 2: Natural Language Generation

The second phase uses the `chat_model` to convert structured weather data into a conversational response that adheres to SAM's personality.

The system prompt at [SAM/tools/weather_search/weather_tool.py:31-53](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L31-L53) enforces strict rules:

1. Only use information between `__TOOL_DATA__` and `__END_TOOL_DATA__` markers
2. Never invent, guess, or assume facts not explicitly provided
3. Write in natural, conversational language
4. Include all provided facts without omission
5. Do not add extra details not present in the data

Tool output is wrapped in special markers at [SAM/tools/weather_search/weather_tool.py:81-82](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L81-L82):

```
__TOOL_DATA__
{JSON weather data}
__END_TOOL_DATA__
```

The final LLM call at [SAM/tools/weather_search/weather_tool.py:87-96](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L87-L96) includes:
- System prompt (personality + tool data rules)
- Message history including the tool response
- 16384 context window
- Temperature 0.2 for consistent output
- `think: True` option enabled

**Sources:** [SAM/tools/weather_search/weather_tool.py:31-96](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L31-L96)

## Data Flow Diagram

```mermaid
flowchart TD
    Input["User Message:<br/>'What's the weather in Orlando, FL?'"]
    
    P1Start["Phase 1 Start<br/>weather_search()"]
    P1LLM["Ollama Chat Call<br/>model: tool_model<br/>tools: [get_the_weather]<br/>options: {temperature: 0.2}"]
    
    ToolCheck{"tool_calls<br/>present?"}
    
    ExtractParams["Extract Parameters:<br/>state='FL'<br/>city='Orlando'"]
    
    CallFunc["available_functions['get_the_weather']<br/>(**tool.function.arguments)"]
    
    GetWeather["get_weather(state, city)<br/>weather_api.py"]
    
    Geocode["geocode_city()<br/>Nominatim API"]
    GeoResult["lat, lon, city, state"]
    
    Forecast["get_current_forecast()<br/>Weather.gov API"]
    ForecastResult["{location, summary, details}"]
    
    WrapData["Wrap in markers:<br/>__TOOL_DATA__<br/>{JSON}<br/>__END_TOOL_DATA__"]
    
    P2Start["Phase 2 Start"]
    P2Prompt["Build messages array:<br/>[system_prompt, user_msg, tool_msg]"]
    P2LLM["Ollama Chat Call<br/>model: chat_model<br/>options: {num_ctx: 16384,<br/>temperature: 0.2, think: True}"]
    
    Clean["Clean output:<br/>- Fix apostrophes<br/>- Fix name typos"]
    Split["split_response()<br/>Discord message chunks"]
    
    Output["Return:<br/>{content: [...], message: ChatResponse,<br/>prompt: str}"]
    
    Input --> P1Start
    P1Start --> P1LLM
    P1LLM --> ToolCheck
    
    ToolCheck -->|Yes| ExtractParams
    ToolCheck -->|No| P2Start
    
    ExtractParams --> CallFunc
    CallFunc --> GetWeather
    GetWeather --> Geocode
    Geocode --> GeoResult
    GeoResult --> Forecast
    Forecast --> ForecastResult
    ForecastResult --> WrapData
    WrapData --> P2Start
    
    P2Start --> P2Prompt
    P2Prompt --> P2LLM
    P2LLM --> Clean
    Clean --> Split
    Split --> Output
    
    style P1LLM fill:#e0e0e0,stroke:#333,stroke-width:2px
    style P2LLM fill:#e0e0e0,stroke:#333,stroke-width:2px
    style GetWeather fill:#f0f0f0,stroke:#333,stroke-width:2px
```

**Sources:** [SAM/tools/weather_search/weather_tool.py:56-115](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L56-L115), [SAM/tools/weather_search/weather_api.py:55-66](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L55-L66)

## External API Integration

### Geocoding via Nominatim

The `geocode_city()` function at [SAM/tools/weather_search/weather_api.py:17-27](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L17-L27) converts city names to geographic coordinates using OpenStreetMap's Nominatim API.

**Request Parameters:**
- `q`: City name (e.g., "Orlando, FL")
- `format`: "json"
- `limit`: 1

**Response Processing:**
The function extracts latitude, longitude, city name, and state from the `display_name` field using `extract_city_state()` [SAM/tools/weather_search/weather_api.py:30-37](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L30-L37).

**Sources:** [SAM/tools/weather_search/weather_api.py:17-37](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L17-L37)

### Weather Forecast via Weather.gov

The `get_current_forecast()` function at [SAM/tools/weather_search/weather_api.py:40-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L40-L52) retrieves weather data through a two-step process:

1. **Points API** [SAM/tools/weather_search/weather_api.py:41-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L41-L44): Query `https://api.weather.gov/points/{lat},{lon}` to get the forecast URL
2. **Forecast API** [SAM/tools/weather_search/weather_api.py:46-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L46-L52): Query the returned forecast URL to get period data

The function returns the first period (`periods[0]`) containing current/immediate forecast information.

**Sources:** [SAM/tools/weather_search/weather_api.py:40-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L40-L52)

### API Response Structure

The `get_weather()` function at [SAM/tools/weather_search/weather_api.py:55-66](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L55-L66) assembles the final response:

```python
{
    "location": f"{city}, {state}",
    "summary": f"{current['name']}: {current['temperature']} {current['temperatureUnit']}, {current['shortForecast']}",
    "details": current["detailedForecast"]
}
```

**Sources:** [SAM/tools/weather_search/weather_api.py:55-66](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L55-L66)

## Integration with SAM Core

### Invocation from LLM Pipeline

The weather search tool is invoked from the main LLM pipeline when a weather request is classified. The `classify_request()` function determines request type, and if classified as `"weather_search"`, the pipeline calls `weather_search()` with the user's message.

For details on request classification, see [[LLM Pipeline Orchestration]].

**Sources:** Based on system architecture diagrams

### Response Format Compatibility

The tool returns data in the format expected by the LLM pipeline:

| Field | Pipeline Usage |
|-------|----------------|
| `content` | Sent to Discord channel via `_send_response()` |
| `message` | Logged to disk and used for message history |
| `prompt` | Included in message logs for debugging |

The `split_response()` utility at [SAM/tools/weather_search/weather_tool.py:112](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L112) ensures responses respect Discord's message length limits.

**Sources:** [SAM/tools/weather_search/weather_tool.py:110-115](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L110-L115)

## Configuration and Dependencies

### Environment Variables

The weather API requires a `USER_AGENT` environment variable loaded from `.env` at [SAM/tools/weather_search/weather_api.py:8-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L8-L13):

```python
HEADERS = {
    "User-Agent": os.getenv("USER_AGENT")
}
```

**Sources:** [SAM/tools/weather_search/weather_api.py:8-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L8-L13)

### External Dependencies

| Package | Purpose | Import Location |
|---------|---------|-----------------|
| `ollama` | LLM API client | [weather_tool.py:5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/weather_tool.py#L5) |
| `requests` | HTTP client for APIs | [weather_api.py:3](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/weather_api.py#L3) |
| `en_core_web_sm` | spaCy NLP model | [weather_search_determinator.py:1](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/weather_search_determinator.py#L1) |

**Sources:** [SAM/tools/weather_search/weather_tool.py:5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L5), [SAM/tools/weather_search/weather_api.py:3](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L3), [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:1](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L1)

### Logging

The weather tool uses the standardized logging infrastructure via `setup_logger(__name__)` at [SAM/tools/weather_search/weather_tool.py:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L13). Log output includes:

- Function call invocations with arguments [weather_tool.py:73](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/weather_tool.py#L73)
- Function output data [weather_tool.py:75](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/weather_tool.py#L75)
- Complete request/response pairs [weather_tool.py:103-108](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/weather_tool.py#L103-L108)

For details on the logging system, see [[Utility Scripts & Rate Limiting]].

**Sources:** [SAM/tools/weather_search/weather_tool.py:10-108](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L10-L108)

## Error Handling

The system implements error handling at multiple levels:

1. **Geocoding failures**: `geocode_city()` raises `ValueError` if no results found [weather_api.py:25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/weather_api.py#L25)
2. **HTTP errors**: API calls use `raise_for_status()` [weather_api.py:22, 43, 49](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/weather_api.py:22, 43, 49)
3. **Missing functions**: Logs error if tool function not in `available_functions` [weather_tool.py:77](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/weather_tool.py#L77)
4. **No tool output**: Logs informational message if no tool calls detected [weather_tool.py:84](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/weather_tool.py#L84)

**Sources:** [SAM/tools/weather_search/weather_api.py:22-49](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L22-L49), [SAM/tools/weather_search/weather_tool.py:77-84](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L77-L84)

---

---

## Purpose and Scope

This page documents the NLP-based weather request detection system, which determines whether a user's message is requesting weather information. This detection is the first stage of the weather search tool pipeline and is implemented using spaCy's natural language processing capabilities.

For information about the weather API integration and data retrieval, see [[Weather Search Tool]]. For information about the LLM pipeline that processes detected weather requests, see [[Weather Search Tool]].

## Overview

Weather request detection is implemented in the `is_weather_request()` function, which uses a three-criteria classification system. A message is classified as a weather request only if it satisfies **all three** of the following conditions:

1. **Location**: Contains a recognized geographic entity (GPE or LOC)
2. **Weather Topic**: Includes weather-related keywords
3. **Intent**: Demonstrates interrogative or imperative intent

The system uses spaCy's `en_core_web_sm` model for entity recognition and dependency parsing.

**Detection Flow Diagram**

```mermaid
flowchart TD
    Input["User Message Text"]
    Parse["nlp(text)<br/>spaCy NER and Parsing"]
    
    CheckLoc{"_has_location(doc)<br/>GPE or LOC entities?"}
    CheckTopic{"_has_weather_topic(doc)<br/>Weather keywords?"}
    CheckIntent{"_has_weather_intent(doc)<br/>Question/Request?"}
    
    Reject1["Return False<br/>Not a weather request"]
    Reject2["Return False<br/>Not a weather request"]
    Reject3["Return False<br/>Not a weather request"]
    Accept["Return True<br/>Weather request detected"]
    
    Input --> Parse
    Parse --> CheckLoc
    CheckLoc -->|No| Reject1
    CheckLoc -->|Yes| CheckTopic
    CheckTopic -->|No| Reject2
    CheckTopic -->|Yes| CheckIntent
    CheckIntent -->|No| Reject3
    CheckIntent -->|Yes| Accept
```

Sources: [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:57-97](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L57-L97)

## Three-Criteria Classification System

### Criterion 1: Location Detection

The `_has_location()` function extracts geographic entities using spaCy's named entity recognition (NER). It searches for entities labeled as `GPE` (Geopolitical Entity) or `LOC` (Location).

**Function Signature**
```
_has_location(doc) -> tuple[bool, list[str]]
```

**Returns**: A tuple containing a boolean indicating if locations were found, and a list of detected location strings.

**Entity Mapping**

| Entity Label | Description | Example |
|--------------|-------------|---------|
| `GPE` | Geopolitical Entity | "Columbus", "Ohio", "United States" |
| `LOC` | Location | "Hell Gate", "North Pole" |

The function extracts all entities matching these labels and returns both the presence indicator and the actual location strings for debugging purposes.

Sources: [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:41-46](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L41-L46)

### Criterion 2: Weather Topic Detection

The `_has_weather_topic()` function checks if the message contains weather-related vocabulary by matching tokens against the `WEATHER_KEYWORDS` set.

**Function Signature**
```
_has_weather_topic(doc) -> tuple[bool, list[str]]
```

**Returns**: A tuple containing a boolean indicating if weather topics were found, and a list of matched keywords.

**Weather Keyword Set**

The `WEATHER_KEYWORDS` set contains lemmatized weather-related terms:

| Category | Keywords |
|----------|----------|
| General | `weather`, `temperature`, `forecast` |
| Precipitation | `rain`, `snow`, `storm` |
| Conditions | `sunny`, `cloudy` |
| Temperature | `hot`, `cold`, `warm`, `chilly` |

The function lemmatizes each token and checks for case-insensitive matches, ensuring variations like "rainy", "raining", or "rained" all match the lemma "rain".

Sources: [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:5-9](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L5-L9), [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:49-54](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L49-L54)

### Criterion 3: Intent Detection

The `_has_weather_intent()` function determines if the message expresses interrogative or imperative intent through linguistic analysis.

**Function Signature**
```
_has_weather_intent(doc) -> bool
```

**Intent Detection Strategy Diagram**

```mermaid
flowchart TD
    Start["Message Sentence"]
    
    Check1{"Ends with '?'"}
    Check2{"Has auxiliary verb<br/>aux dependency<br/>be/do/will/can/should"}
    Check3{"Contains<br/>INTERROGATIVE_WORDS<br/>what/how/is/will/etc"}
    Check4{"Root verb is<br/>REQUEST_VERBS<br/>tell/check/give/show"}
    
    Intent["Intent Detected<br/>Return True"]
    NoIntent["No Intent<br/>Return False"]
    
    Start --> Check1
    Check1 -->|Yes| Intent
    Check1 -->|No| Check2
    Check2 -->|Yes| Intent
    Check2 -->|No| Check3
    Check3 -->|Yes| Intent
    Check3 -->|No| Check4
    Check4 -->|Yes| Intent
    Check4 -->|No| NoIntent
```

The function employs four detection strategies:

1. **Explicit Question Mark**: Any sentence ending with "?" indicates interrogative intent
2. **Auxiliary Verb Analysis**: Detects auxiliary verbs (`aux` dependency) with lemmas in `{be, do, will, can, should}`
3. **Interrogative Word Presence**: Checks for words in `INTERROGATIVE_WORDS`
4. **Imperative Verb Detection**: Identifies root verbs with lemmas in `REQUEST_VERBS`

**Request Verb Set**

The `REQUEST_VERBS` set contains verbs commonly used in imperative weather requests:
```
{"tell", "check", "give", "show", "get", "forecast", "look"}
```

**Interrogative Word Set**

The `INTERROGATIVE_WORDS` set includes common question words:
```
{"what", "whats", "how", "is", "are", "will", "can", "should"}
```

Sources: [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:11-15](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L11-L15), [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:17-36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L17-L36)

## Main Detection Function

### is_weather_request()

**Function Signature**
```
is_weather_request(text: str, debug=False) -> bool
```

**Parameters**:
- `text`: The message content to analyze
- `debug`: Optional boolean to enable diagnostic output

**Return Value**: `True` if all three criteria are satisfied, `False` otherwise

**Processing Flow**

```mermaid
flowchart LR
    Input["text: str"]
    EmptyCheck{"Empty or<br/>whitespace only?"}
    NLP["doc = nlp(text)<br/>spaCy processing"]
    
    Loc["has_loc, locs =<br/>_has_location(doc)"]
    Topic["has_topic, topics =<br/>_has_weather_topic(doc)"]
    Intent["has_intent =<br/>_has_weather_intent(doc)"]
    
    FalseEmpty["Return False"]
    FalseLoc["Return False<br/>(no location)"]
    FalseTopic["Return False<br/>(no weather topic)"]
    FalseIntent["Return False<br/>(no intent)"]
    TrueAll["Return True"]
    
    Input --> EmptyCheck
    EmptyCheck -->|Yes| FalseEmpty
    EmptyCheck -->|No| NLP
    NLP --> Loc
    Loc -->|False| FalseLoc
    Loc -->|True| Topic
    Topic -->|False| FalseTopic
    Topic -->|True| Intent
    Intent -->|False| FalseIntent
    Intent -->|True| TrueAll
```

The function short-circuits evaluation, returning `False` immediately when any criterion fails. This optimization avoids unnecessary processing when early criteria are not met.

Sources: [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:57-97](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L57-L97)

## Debug Mode

When `debug=True`, the function outputs diagnostic information explaining the classification decision. This is useful for testing and understanding edge cases.

**Debug Output Examples**

| Scenario | Debug Output |
|----------|--------------|
| Empty text | `"Empty text → False"` |
| No location | `"No location found. Entities: [('today', 'DATE'), ...]"` |
| No weather topic | `"No weather topic found. Tokens matching keywords: []"` |
| No intent | `"No intent detected. Sentence root: weather, pos: NOUN, lemma: weather"` |
| All criteria met | `"Location found: ['Columbus']"` <br> `"Weather topic found: ['weather']"` <br> `"Intent detected"` |

The debug mode prints intermediate results from each helper function, including:
- All detected entities with their labels
- Matched weather keywords
- Sentence root, part-of-speech, and lemma for intent analysis

Sources: [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:62-96](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L62-L96)

## spaCy Model Integration

**Model Loading**

```mermaid
flowchart LR
    Import["import en_core_web_sm"]
    Load["nlp = en_core_web_sm.load()"]
    Global["Global nlp object<br/>shared across calls"]
    
    Import --> Load
    Load --> Global
```

The system loads the `en_core_web_sm` model once at module import time and stores it in a global `nlp` object. This model provides:

- **Named Entity Recognition (NER)**: Identifies GPE and LOC entities
- **Part-of-Speech Tagging**: Determines token roles (VERB, NOUN, etc.)
- **Dependency Parsing**: Analyzes syntactic relationships (aux, root, etc.)
- **Lemmatization**: Normalizes words to their base forms

Sources: [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:1-3](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L1-L3)

## Code Entity Reference

**Primary Function**
- `is_weather_request(text: str, debug=False) -> bool` - Main entry point for weather request detection

**Helper Functions**
- `_has_location(doc) -> tuple[bool, list[str]]` - Location entity extraction
- `_has_weather_topic(doc) -> tuple[bool, list[str]]` - Weather keyword matching
- `_has_weather_intent(doc) -> bool` - Interrogative/imperative intent detection

**Global Constants**
- `nlp` - Loaded spaCy model instance (`en_core_web_sm`)
- `WEATHER_KEYWORDS` - Set of weather-related lemmas
- `REQUEST_VERBS` - Set of imperative verb lemmas
- `INTERROGATIVE_WORDS` - Set of question word lemmas

**Module Location**
- [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py)

Sources: [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:1-98](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L1-L98)

## Example Classifications

| User Message | Location | Topic | Intent | Result |
|--------------|----------|-------|--------|--------|
| "What's the weather in Columbus?" | ✓ (Columbus) | ✓ (weather) | ✓ (What's) | `True` |
| "Tell me the forecast for Ohio" | ✓ (Ohio) | ✓ (forecast) | ✓ (Tell) | `True` |
| "Is it raining in Seattle?" | ✓ (Seattle) | ✓ (raining) | ✓ (Is) | `True` |
| "The weather is nice" | ✗ (no location) | ✓ (weather) | ✗ (statement) | `False` |
| "I'm in Boston today" | ✓ (Boston) | ✗ (no weather) | ✗ (statement) | `False` |
| "What are the clouds like?" | ✗ (no location) | ✓ (clouds) | ✓ (What) | `False` |

Sources: [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:57-97](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L57-L97)

---

---

## Purpose and Scope

This document details the technical implementation of SAM's weather data retrieval system, specifically how the codebase integrates with external APIs to fetch and format weather information. This covers the geocoding service (Nominatim), the National Weather Service API (api.weather.gov), state capital resolution, and the public functions that orchestrate these services.

For information about how weather requests are detected from user messages, see [[Weather Search Tool]]. For information about how weather data is formatted and presented to users through the LLM pipeline, see [[Weather Search Tool]].

## Overview

The weather API integration layer provides the bridge between location-based user requests and structured weather data. The system follows a three-stage pipeline:

1. **Location Resolution**: Convert city/state strings to geographic coordinates using geocoding
2. **Weather Data Retrieval**: Query the National Weather Service API using coordinates
3. **Data Formatting**: Structure the response for consumption by the LLM pipeline

**Architecture Diagram**

```mermaid
flowchart TD
    Input["User Request<br/>(city, state)"]
    StateCheck{"City<br/>Provided?"}
    GetCapital["get_capital(state)"]
    Geocode["geocode_city(session, city)"]
    Nominatim["Nominatim API<br/>(OpenStreetMap)"]
    ExtractCityState["extract_city_state()"]
    GetForecast["get_current_forecast(session, lat, lon)"]
    PointsAPI["api.weather.gov/points/<br/>{lat},{lon}"]
    ForecastAPI["api.weather.gov/forecast"]
    FormatResponse["Format Response<br/>{location, summary, details}"]
    Output["Weather Data<br/>Dictionary"]
    
    Input --> StateCheck
    StateCheck -->|"No"| GetCapital
    StateCheck -->|"Yes"| Geocode
    GetCapital --> Geocode
    Geocode --> Nominatim
    Nominatim --> ExtractCityState
    ExtractCityState --> GetForecast
    GetForecast --> PointsAPI
    PointsAPI --> ForecastAPI
    ForecastAPI --> FormatResponse
    FormatResponse --> Output
```

Sources: [SAM/tools/weather_search/weather_api.py:55-66](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L55-L66)

## Geocoding Service Integration

The system uses the OpenStreetMap Nominatim API for converting city names to geographic coordinates. This service is accessed through the `geocode_city` function.

**Geocoding Process**

```mermaid
flowchart LR
    Input["City String<br/>(e.g., 'Orlando, FL')"]
    BuildRequest["Build Request<br/>URL: nominatim.openstreetmap.org/search<br/>params: {q, format, limit}"]
    HTTPGet["HTTP GET Request<br/>User-Agent: 'city-geocoder'"]
    ParseJSON["Parse JSON Response"]
    ValidateResults{"Results<br/>Empty?"}
    Extract["extract_city_state()<br/>Parse display_name"]
    Return["Return<br/>(lat, lon, city_name, state)"]
    Error["Raise ValueError"]
    
    Input --> BuildRequest
    BuildRequest --> HTTPGet
    HTTPGet --> ParseJSON
    ParseJSON --> ValidateResults
    ValidateResults -->|"Yes"| Error
    ValidateResults -->|"No"| Extract
    Extract --> Return
```

Sources: [SAM/tools/weather_search/weather_api.py:17-27](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L17-L27)

### Function: `geocode_city`

| Parameter | Type | Description |
|-----------|------|-------------|
| `session` | `requests.Session` | HTTP session for connection pooling |
| `city` | `str` | City name (may include state) |
| **Returns** | `tuple[float, float, str, str]` | `(latitude, longitude, city_name, state)` |

The function sends a GET request to Nominatim with the following parameters:
- `q`: The city search query
- `format`: `"json"` for JSON response
- `limit`: `1` to return only the best match

Sources: [SAM/tools/weather_search/weather_api.py:17-27](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L17-L27)

### Function: `extract_city_state`

Parses the Nominatim `display_name` field to extract structured location data. The display name follows the format: `"City, County, State, Country"`.

| Component | Extraction Method |
|-----------|-------------------|
| City | First element (`parts[0]`) |
| State | Second-to-last element (`parts[-2]`) |
| Country | Last element (unused) |

The function raises a `ValueError` if the display name has fewer than 3 comma-separated parts.

Sources: [SAM/tools/weather_search/weather_api.py:30-37](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L30-L37)

## National Weather Service API Integration

SAM uses the NOAA National Weather Service API (api.weather.gov) to retrieve weather forecasts. This API is chosen because it:
- Provides free, reliable weather data for US locations
- Requires no API key
- Returns structured JSON with detailed forecasts

### API Request Flow

The weather retrieval follows a two-step process required by the NWS API architecture:

```mermaid
sequenceDiagram
    participant Client as get_current_forecast()
    participant Points as api.weather.gov/points
    participant Forecast as api.weather.gov/forecast
    
    Client->>Points: GET /points/{lat},{lon}
    Note over Points: Returns metadata including<br/>forecast URL
    Points-->>Client: {"properties": {"forecast": "..."}}
    
    Client->>Forecast: GET {forecast_url}
    Note over Forecast: Returns period-based<br/>forecast data
    Forecast-->>Client: {"properties": {"periods": [...]}}
    
    Note over Client: Extract periods[0]<br/>(current period)
```

Sources: [SAM/tools/weather_search/weather_api.py:40-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L40-L52)

### Function: `get_current_forecast`

| Parameter | Type | Description |
|-----------|------|-------------|
| `session` | `requests.Session` | HTTP session for request |
| `lat` | `float` | Latitude coordinate |
| `lon` | `float` | Longitude coordinate |
| **Returns** | `dict` | Current forecast period data |

**Request Headers**

All requests to api.weather.gov include a custom `User-Agent` header, loaded from the environment variable `USER_AGENT`. The NWS API requires this header to identify the requesting application.

Sources: [SAM/tools/weather_search/weather_api.py:11-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L11-L13), [SAM/tools/weather_search/weather_api.py:40-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L40-L52)

### Forecast Period Structure

The returned period dictionary from api.weather.gov contains:

| Field | Type | Example |
|-------|------|---------|
| `name` | `str` | `"This Afternoon"` |
| `temperature` | `int` | `72` |
| `temperatureUnit` | `str` | `"F"` |
| `shortForecast` | `str` | `"Partly Cloudy"` |
| `detailedForecast` | `str` | Full description paragraph |

Sources: [SAM/tools/weather_search/weather_api.py:62-65](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L62-L65)

## State Capital Resolution

The system includes a fallback mechanism via `get_capital(state)` from the `state_capitals` module. When a user provides only a state without specifying a city, the system defaults to querying the state capital.

```mermaid
flowchart TD
    CheckCity{"city<br/>parameter<br/>empty?"}
    UseProvided["Use provided city"]
    GetCapital["city = get_capital(state)"]
    Proceed["Proceed to geocoding"]
    
    CheckCity -->|"No"| UseProvided
    CheckCity -->|"Yes"| GetCapital
    UseProvided --> Proceed
    GetCapital --> Proceed
```

Sources: [SAM/tools/weather_search/weather_api.py:55-60](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L55-L60), [SAM/tools/weather_search/weather_api.py:69-74](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L69-L74)

## Public API Functions

The weather API module exposes two primary functions with similar behavior but different output formats.

### Function: `get_weather`

Primary function used by the LLM pipeline. Returns structured data suitable for tool integration.

**Signature**
```python
def get_weather(state="", city="") -> dict
```

**Parameters**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `state` | `str` | `""` | US state name or abbreviation |
| `city` | `str` | `""` | City name (optional) |

**Return Value**

Returns a dictionary with the following structure:

```python
{
    "location": str,        # "City, State"
    "summary": str,         # "{Period}: {temp} {unit}, {short_forecast}"
    "details": str          # Detailed forecast text
}
```

**Example Usage**
```python
result = get_weather(state="FL", city="Orlando")
# {
#     "location": "Orlando, Florida",
#     "summary": "This Afternoon: 75 F, Partly Cloudy",
#     "details": "Partly cloudy, with a high near 75..."
# }
```

Sources: [SAM/tools/weather_search/weather_api.py:55-66](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L55-L66)

### Function: `slash_get_weather`

Alternative function that returns a pre-formatted string, primarily for slash command integration.

**Signature**
```python
def slash_get_weather(city="", state="") -> str
```

**Parameters**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `city` | `str` | `""` | City name (optional) |
| `state` | `str` | `""` | US state name or abbreviation |

**Return Value**

Returns a formatted string ready for direct display:

```
The current weather in {city}, {state},
{period_name}:
{temperature} {unit},
{detailed_forecast}
```

Sources: [SAM/tools/weather_search/weather_api.py:69-81](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L69-L81)

## Complete Data Flow

**End-to-End Weather Retrieval**

```mermaid
flowchart TB
    subgraph Input["Input Parameters"]
        StateParam["state: str"]
        CityParam["city: str"]
    end
    
    subgraph Resolution["Location Resolution"]
        CheckEmpty{"city<br/>empty?"}
        GetCap["get_capital(state)"]
        GeoCity["geocode_city(session,<br/>city + ', ' + state)"]
    end
    
    subgraph Nominatim["Nominatim Geocoding"]
        NomAPI["nominatim.openstreetmap.org/search"]
        ParseDisplay["extract_city_state(display_name)"]
        LatLon["Return: lat, lon, city, state"]
    end
    
    subgraph NWS["National Weather Service"]
        Points["GET api.weather.gov/points/{lat},{lon}"]
        ExtractURL["Extract forecast URL"]
        Forecast["GET {forecast_url}"]
        ExtractPeriod["Extract periods[0]"]
    end
    
    subgraph Output["Response Formatting"]
        BuildDict["Build response dict"]
        ReturnData["Return: {location, summary, details}"]
    end
    
    StateParam --> CheckEmpty
    CityParam --> CheckEmpty
    CheckEmpty -->|"Yes"| GetCap
    CheckEmpty -->|"No"| GeoCity
    GetCap --> GeoCity
    
    GeoCity --> NomAPI
    NomAPI --> ParseDisplay
    ParseDisplay --> LatLon
    
    LatLon --> Points
    Points --> ExtractURL
    ExtractURL --> Forecast
    Forecast --> ExtractPeriod
    
    ExtractPeriod --> BuildDict
    BuildDict --> ReturnData
```

Sources: [SAM/tools/weather_search/weather_api.py:55-66](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L55-L66)

## Session Management

Both `get_weather` and `slash_get_weather` use Python's `requests.Session` as a context manager. This provides:

- **Connection Pooling**: Reuses TCP connections between geocoding and forecast requests
- **Automatic Cleanup**: Session closes automatically upon function exit
- **Performance**: Reduces latency for sequential API calls

The session is created once per weather request and shared between `geocode_city` and `get_current_forecast`.

Sources: [SAM/tools/weather_search/weather_api.py:59-66](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L59-L66), [SAM/tools/weather_search/weather_api.py:73-81](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L73-L81)

## Error Handling

The module uses exception propagation for error handling:

| Error Type | Trigger | Raised By |
|------------|---------|-----------|
| `ValueError` | Geocoding returns no results | `geocode_city:25`() |
| `ValueError` | Unexpected display_name format | `extract_city_state:34`() |
| `requests.HTTPError` | API request failure | `raise_for_status()` calls |

All HTTP requests use `.raise_for_status()` to convert HTTP error codes into Python exceptions. Error handling is deferred to the calling code in the LLM pipeline layer.

Sources: [SAM/tools/weather_search/weather_api.py:22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L22), [SAM/tools/weather_search/weather_api.py:34](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L34), [SAM/tools/weather_search/weather_api.py:42](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L42), [SAM/tools/weather_search/weather_api.py:48](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L48)

## Configuration

The module loads configuration from environment variables:

| Variable | Usage | Location |
|----------|-------|----------|
| `USER_AGENT` | HTTP User-Agent header for NWS API | [SAM/tools/weather_search/weather_api.py:12](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L12) |

The environment is loaded via `load_dotenv()` at module import time.

Sources: [SAM/tools/weather_search/weather_api.py:1-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_api.py#L1-L13)

---

---

This document explains the two-stage LLM pipeline used to generate natural language weather responses. After weather request detection ([[Weather Search Tool]]) and API integration ([[Weather Search Tool]]) retrieve weather data, this pipeline converts structured weather information into conversational responses while preventing hallucination through constrained generation.

## Overview

The weather LLM pipeline implements a two-stage architecture where a specialized `tool_model` detects and invokes weather functions, then a `chat_model` generates natural language responses constrained to only the facts provided in tool output. This separation ensures accurate, fact-based weather information delivery.

**Sources:** [SAM/tools/weather_search/weather_tool.py:1-129](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L1-L129)

## Pipeline Architecture

The following diagram illustrates the complete two-stage pipeline flow:

```mermaid
flowchart TD
    Input["User message<br/>(e.g., 'whats the weather in Columbus?')"]
    
    subgraph Stage1["Stage 1: Tool Detection & Invocation"]
        InitMsg["messages list:<br/>[{'role': 'user', 'content': message}]"]
        ToolModelCall["asyncio.to_thread(chat)<br/>model: tool_model<br/>tools: [get_the_weather]<br/>temperature: 0.2"]
        ToolResponse["ChatResponse<br/>with tool_calls"]
        
        CheckTools{"response.message<br/>.tool_calls?"}
        
        ExtractCall["Extract tool.function.name<br/>and tool.function.arguments"]
        LookupFunc["available_functions.get()<br/>→ get_the_weather"]
        ExecuteFunc["function_to_call(**arguments)<br/>→ get_weather(state, city)"]
        ToolOutput["tool_output dict:<br/>{location, summary, details}"]
    end
    
    subgraph Stage2["Stage 2: Response Generation"]
        WrapData["Wrap in markers:<br/>__TOOL_DATA__<br/>{json.dumps(tool_output)}<br/>__END_TOOL_DATA__"]
        AppendTool["messages.append()<br/>role: 'tool'<br/>content: wrapped data"]
        
        SystemPrompt["system_prompt:<br/>personality_system_prompt +<br/>strict fact-only rules"]
        
        FinalCall["chat()<br/>model: chat_model<br/>messages: [system] + messages<br/>temperature: 0.2<br/>think: True"]
        
        FinalResponse["ChatResponse<br/>with natural language"]
        ExtractContent["final_response.message.content"]
        Cleanup["regex: s/Evanski_/Evanski/"]
        SplitResp["split_response(cleaned)"]
    end
    
    Output["Return dict:<br/>{content, message, prompt}"]
    
    Input --> InitMsg
    InitMsg --> ToolModelCall
    ToolModelCall --> ToolResponse
    ToolResponse --> CheckTools
    
    CheckTools -->|"Yes"| ExtractCall
    CheckTools -->|"No"| NoToolLog["logger.info('No tool output')"]
    
    ExtractCall --> LookupFunc
    LookupFunc --> ExecuteFunc
    ExecuteFunc --> ToolOutput
    ToolOutput --> WrapData
    
    NoToolLog --> FinalCall
    
    WrapData --> AppendTool
    AppendTool --> FinalCall
    SystemPrompt --> FinalCall
    
    FinalCall --> FinalResponse
    FinalResponse --> ExtractContent
    ExtractContent --> Cleanup
    Cleanup --> SplitResp
    SplitResp --> Output
```

**Sources:** [SAM/tools/weather_search/weather_tool.py:56-115](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L56-L115)

## Stage 1: Tool Detection and Invocation

The first stage uses `tool_model` to analyze the user message and determine if a weather tool should be invoked.

### Model and Configuration

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `tool_model` | `'huihui_ai/llama3.2-abliterate'` | Specialized model for tool detection |
| `temperature` | `0.2` | Low temperature for deterministic tool calling |
| `stream` | `False` | Synchronous response required for tool parsing |

**Sources:** [SAM/tools/weather_search/weather_tool.py:15](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L15), [SAM/tools/weather_search/weather_tool.py:60-67](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L60-L67)

### Tool Call Detection and Execution

The pipeline constructs an initial message list with the user's content, then invokes the tool model:

```mermaid
flowchart LR
    UserMsg["User message string"]
    MsgList["messages = [<br/>{'role': 'user',<br/>'content': message}<br/>]"]
    
    Chat["chat(<br/>model=tool_model,<br/>messages=messages,<br/>tools=[get_the_weather]<br/>)"]
    
    Response["response: ChatResponse"]
    
    ToolCalls["response.message<br/>.tool_calls"]
    
    Iterate["for tool in tool_calls"]
    FuncName["tool.function.name"]
    FuncArgs["tool.function.arguments"]
    
    Lookup["available_functions<br/>.get(name)"]
    
    Execute["function_to_call<br/>(**arguments)"]
    
    Output["tool_output: dict"]
    
    UserMsg --> MsgList
    MsgList --> Chat
    Chat --> Response
    Response --> ToolCalls
    ToolCalls --> Iterate
    Iterate --> FuncName
    Iterate --> FuncArgs
    FuncName --> Lookup
    FuncArgs --> Execute
    Lookup --> Execute
    Execute --> Output
```

**Sources:** [SAM/tools/weather_search/weather_tool.py:57-78](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L57-L78)

### Available Functions Registry

The `available_functions` dictionary maps function names to callables:

```python
available_functions = {
    'get_the_weather': get_the_weather,
}
```

The `get_the_weather` wrapper function accepts `state` and optional `city` parameters and delegates to `get_weather()` from the weather API module.

**Sources:** [SAM/tools/weather_search/weather_tool.py:19-28](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L19-L28)

### Tool Output Handling

If tool calls are detected, the pipeline:

1. Iterates through `response.message.tool_calls`
2. Looks up each function in `available_functions`
3. Executes with unpacked arguments: `function_to_call(**tool.function.arguments)`
4. Logs function name, arguments, and output
5. Stores result in `tool_output` variable

If no tool calls exist, logs "No tool output available to pass to the model."

**Sources:** [SAM/tools/weather_search/weather_tool.py:69-84](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L69-L84)

## Stage 2: Natural Language Response Generation

The second stage uses `chat_model` to convert structured weather data into conversational responses.

### The __TOOL_DATA__ Marker Pattern

The pipeline wraps tool output in special markers to constrain the LLM's response generation:

```
__TOOL_DATA__
{
  "location": "Columbus, Ohio",
  "summary": "Tonight: 40 F, Mostly Cloudy",
  "details": "Mostly cloudy, with a low around 40..."
}
__END_TOOL_DATA__
```

This wrapped content is appended to the message list with role `'tool'`:

```python
tool_message_content = f"__TOOL_DATA__\n{json.dumps(tool_output)}\n__END_TOOL_DATA__"
messages.append({'role': 'tool', 'content': tool_message_content, 'tool_name': tool.function.name})
```

**Sources:** [SAM/tools/weather_search/weather_tool.py:79-82](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L79-L82)

### Final Model Call Configuration

The chat model is invoked with enhanced configuration:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `model` | `'SAM-deepseek-r1'` | Primary chat model with thinking capability |
| `num_ctx` | `16384` | Context window size |
| `temperature` | `0.2` | Low temperature for fact-based responses |
| `think` | `True` | Enables chain-of-thought reasoning |
| `stream` | `False` | Synchronous response required |

The messages list includes:
1. System message with `system_prompt`
2. Original user message
3. Tool response with wrapped data (if tool was called)

**Sources:** [SAM/tools/weather_search/weather_tool.py:87-96](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L87-L96)

## System Prompt Construction

The `system_prompt` combines SAM's personality with strict constraints on tool data usage.

```mermaid
graph TD
    PersonalityPrompt["personality_system_prompt<br/>(from llm_module.system_prompts)"]
    
    ConstraintRules["Constraint Rules:<br/>1. Only use __TOOL_DATA__ content<br/>2. No invention/guessing<br/>3. Natural language allowed<br/>4. No extra details<br/>5. Include all provided facts"]
    
    Example["Example input/output pair"]
    
    FinalPrompt["system_prompt<br/>(combined string)"]
    
    PersonalityPrompt --> FinalPrompt
    ConstraintRules --> FinalPrompt
    Example --> FinalPrompt
```

### Constraint Rules

The system prompt enforces five strict rules:

1. **Data Source**: Only use information between `__TOOL_DATA__` and `__END_TOOL_DATA__`
2. **No Fabrication**: Do not invent, guess, or assume any facts not explicitly included
3. **Natural Language**: May write conversationally, but every statement must come from input
4. **No Additions**: Do not add extra locations, times, temperatures, conditions, or wind details
5. **Completeness**: Include all facts provided; do not omit anything

**Sources:** [SAM/tools/weather_search/weather_tool.py:31-53](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L31-L53)

### Example Pair

The prompt includes a concrete example demonstrating proper transformation:

**Input:**
```
__TOOL_DATA__
{
  "location": "Columbus, Ohio",
  "summary": "Tonight: 40 F, Mostly Cloudy",
  "details": "Mostly cloudy, with a low around 40. Southwest wind 6 to 13 mph, with gusts as high as 24 mph."
}
__END_TOOL_DATA__
```

**Output:**
```
In Columbus, Ohio, tonight it will be mostly cloudy with a low around 40°F. Southwest winds will range from 6 to 13 mph, with gusts up to 24 mph.
```

This example trains the model to maintain factual accuracy while producing natural prose.

**Sources:** [SAM/tools/weather_search/weather_tool.py:42-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L42-L52)

## Response Processing and Return Value

After the final model call, the pipeline processes the response:

```mermaid
flowchart LR
    Response["final_response:<br/>ChatResponse"]
    
    Extract["output =<br/>final_response.message.content"]
    
    Regex["re.sub(r'\\bEvanski_\\b',<br/>'Evanski', output)"]
    
    Escape["cleaned =<br/>output.replace(\"'\", \"\\\\'\")"]
    
    Split["split_response(cleaned)<br/>(chunks for Discord)"]
    
    BuildDict["Return dict:<br/>{<br/>  'content': chunks,<br/>  'message': final_response,<br/>  'prompt': system_prompt<br/>}"]
    
    Response --> Extract
    Extract --> Regex
    Regex --> Escape
    Escape --> Split
    Split --> BuildDict
```

### Post-Processing Steps

1. **Content Extraction**: Extract `final_response.message.content`
2. **Username Cleanup**: Remove underscore from "Evanski_" (case-insensitive)
3. **Escape Quotes**: Replace `'` with `\'` for downstream processing
4. **Split for Discord**: Use `split_response()` to chunk long messages
5. **Build Return Dictionary**: Package content, full message object, and prompt

**Sources:** [SAM/tools/weather_search/weather_tool.py:98-115](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L98-L115)

### Return Value Structure

The `weather_search()` function returns a dictionary:

| Key | Type | Description |
|-----|------|-------------|
| `content` | `list[str]` | Response chunks split for Discord message length limits |
| `message` | `ChatResponse` | Complete Ollama response object for logging |
| `prompt` | `str` | System prompt used for this generation |

**Sources:** [SAM/tools/weather_search/weather_tool.py:111-115](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L111-L115)

## Logging and Debugging

The pipeline logs extensively for debugging:

```python
logger.info(f'Calling function: {tool.function.name}\nArguments: {tool.function.arguments}')
logger.info(f'Function output: {tool_output}')
logger.info(response)  # Tool model response
logger.info(final_response)  # Chat model response
logger.info(f"""
===================================
CONTENT:  {message}

RESPONSE:  {output}
===================================
""")
```

All logging uses the `setup_logger(__name__)` infrastructure.

**Sources:** [SAM/tools/weather_search/weather_tool.py:10-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L10-L13), [SAM/tools/weather_search/weather_tool.py:73-108](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L73-L108)

## Function Entry Point

The `weather_search()` async function serves as the entry point:

```python
async def weather_search(message):
    # Stage 1: Tool detection and execution
    # Stage 2: Natural language generation
    # Return formatted response
```

It is called from the LLM pipeline's request classification logic when a weather request is detected. The function is async to support non-blocking Discord operations.

**Sources:** [SAM/tools/weather_search/weather_tool.py:56-115](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L56-L115)

## Testing Infrastructure

The module includes a standalone test harness:

```python
async def main():
    query = "whats the weather_search in Hell Gate, Georgia?"
    response = await weather_search(query)
    print(response)

if __name__ == "__main__":
    asyncio.run(main())
```

This allows direct testing of the pipeline without running the full Discord bot.

**Sources:** [SAM/tools/weather_search/weather_tool.py:121-128](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L121-L128)

---
