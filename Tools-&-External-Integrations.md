# Tools & External Integrations

The Tool System provides extensible external capabilities that enhance SAM's core conversational AI functionality. Tools allow SAM to perform specialized operations beyond text generation, including weather forecasting, text-to-speech audio generation, and attachment processing. The system integrates with the LLM Pipeline through request classification and provides structured interfaces for external API interactions.

For core LLM orchestration that invokes these tools, see [[Core Architecture & Message Pipeline]]. For detailed documentation of individual tools, see subsections [[Weather Search Tool]], [[Text-to-Speech (ElevenLabs)]], and [[Vision & Image Processing]].

## Tool Integration Architecture

The Tool System integrates with SAM's core processing pipeline through the `classify_request` function, which analyzes incoming messages and routes them to appropriate handlers.

```mermaid
graph TB
    Message["User Message<br/>(discord.Message)"]
    ClassifyReq["classify_request()<br/>determine_request.py"]
    
    Message --> ClassifyReq
    
    ClassifyReq --> AttachCheck{"Has<br/>attachments?"}
    ClassifyReq --> WeatherCheck{"is_weather_request()?"}
    ClassifyReq --> SearchCheck{"is_search_request()?"}
    ClassifyReq --> DefaultConv["Return 'conversation'"]
    
    AttachCheck -->|"Yes"| ReturnAttach["Return ('attachment',<br/>message_attachments)"]
    AttachCheck -->|"No"| WeatherCheck
    
    WeatherCheck -->|"True"| ReturnWeather["Return ('weather_search',)"]
    WeatherCheck -->|"False"| SearchCheck
    
    SearchCheck -->|"True"| ReturnSearch["Return ('search',)<br/>(DEPRECATED)"]
    SearchCheck -->|"False"| DefaultConv
    
    ReturnAttach --> Pipeline["_generate_response()<br/>LLM Pipeline"]
    ReturnWeather --> Pipeline
    ReturnSearch --> Pipeline
    DefaultConv --> Pipeline
    
    Pipeline --> DownloadAtt["download_attachments()<br/>digest_attachments()"]
    Pipeline --> WeatherTool["weather_search()<br/>weather_tool.py"]
    Pipeline --> DirectLLM["llm_generate_chat_response()"]
    
    style ClassifyReq fill:#f9f9f9,stroke:#333,stroke-width:2px
    style Pipeline fill:#f9f9f9,stroke:#333,stroke-width:2px
```

**Sources:** [SAM/discord_module/determine_request.py:1-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/determine_request.py#L1-L19)

### Request Classification

The `classify_request` function [SAM/discord_module/determine_request.py:6-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/determine_request.py#L6-L19) implements a priority-based classification system:

| Priority | Request Type | Detection Method | Return Value |
|----------|-------------|------------------|--------------|
| 1 | Attachment | `get_message_attachments()` checks for file attachments | `("attachment", message_attachments)` |
| 2 | Weather Search | `is_weather_request()` NLP-based detection | `("weather_search",)` |
| 3 | Web Search | `is_search_request()` keyword detection (DEPRECATED) | `("search",)` |
| 4 | Default Conversation | No special handling needed | `("conversation",)` |

The function returns a tuple where the first element is the request type string, and subsequent elements (if present) contain relevant data like attachment metadata.

**Sources:** [SAM/discord_module/determine_request.py:6-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/determine_request.py#L6-L19)

## Tool Invocation Flow

The following diagram shows how classified requests flow from the LLM Pipeline to specific tool implementations:

```mermaid
sequenceDiagram
    participant User as "Discord User"
    participant Pipeline as "_generate_response()<br/>llm_pipeline.py"
    participant Classify as "classify_request()"
    participant Weather as "weather_search()<br/>weather_tool.py"
    participant Attach as "download_attachments()<br/>digest_attachments()"
    participant LLM as "llm_generate_chat_response()"
    
    User->>Pipeline: "Message + Optional Files"
    Pipeline->>Classify: "classify_request(message, text)"
    
    alt Attachment Detected
        Classify-->>Pipeline: "('attachment', attachments)"
        Pipeline->>Attach: "download_attachments(attachments)"
        Attach-->>Pipeline: "Downloaded file paths"
        Pipeline->>Attach: "digest_attachments(downloaded)"
        Attach-->>Pipeline: "(text_data, image_data)"
        Pipeline->>LLM: "Generate with attachment context"
        LLM-->>Pipeline: "Response"
    else Weather Request
        Classify-->>Pipeline: "('weather_search',)"
        Pipeline->>Weather: "weather_search(message)"
        Weather-->>Pipeline: "{ 'content', 'message', 'prompt' }"
    else Default Conversation
        Classify-->>Pipeline: "('conversation',)"
        Pipeline->>LLM: "llm_generate_chat_response()"
        LLM-->>Pipeline: "Response"
    end
    
    Pipeline-->>User: "Send response to Discord"
```

**Sources:** [SAM/discord_module/determine_request.py:1-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/determine_request.py#L1-L19), [SAM/tools/weather_search/weather_tool.py:56-115](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L56-L115), [SAM/discord_module/discord_functions/utility/download_discord_attachments.py:28-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/utility/download_discord_attachments.py#L28-L95)

## Tool Framework Structure

The tools are organized in the `SAM/tools/` directory with the following structure:

```mermaid
graph TB
    ToolsDir["SAM/tools/<br/>Tools Root Directory"]
    
    ToolsDir --> WeatherDir["weather_search/"]
    ToolsDir --> TTSDir["text_to_speech/"]
    ToolsDir --> VisionDir["vision/<br/>(Referenced but not detailed)"]
    ToolsDir --> WebSearchDir["web_search/<br/>(DEPRECATED)"]
    
    WeatherDir --> WeatherTool["weather_tool.py<br/>Main implementation"]
    WeatherDir --> WeatherAPI["weather_api.py<br/>API integration"]
    WeatherDir --> WeatherDet["weather_determinator/<br/>Detection logic"]
    
    WeatherDet --> DetScript["weather_search_determinator.py<br/>is_weather_request()"]
    WeatherDet --> DetTests["test_weather_search_determinator.py<br/>Unit tests"]
    
    TTSDir --> ElevenLabs["elevenlabs_voice.py<br/>TTS implementation"]
    
    style ToolsDir fill:#f9f9f9,stroke:#333,stroke-width:2px
    style WeatherDir fill:#f9f9f9,stroke:#333,stroke-width:2px
    style TTSDir fill:#f9f9f9,stroke:#333,stroke-width:2px
```

Each tool implements a self-contained module with:
- **Entry point function**: Primary interface called by the LLM Pipeline
- **Detection logic**: Determines when the tool should be invoked
- **External API integration**: Communicates with third-party services
- **Response formatting**: Converts API data into LLM-compatible or user-facing formats

**Sources:** [SAM/tools/weather_search/weather_tool.py:1-129](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L1-L129), [SAM/tools/weather_search/weather_determinator/weather_search_determinator.py:1-98](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_determinator/weather_search_determinator.py#L1-L98), [SAM/discord_module/discord_functions/cogs/slash_commands/tts.py:1-41](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/cogs/slash_commands/tts.py#L1-L41)

## Configuration and Dependencies

Tools utilize shared system components and configurations:

| Component | Purpose | Implementation |
|-----------|---------|----------------|
| System Logging | Standardized logging across all tools | `setup_logger(__name__)` from `utility_scripts/system_logging.py` |
| System Prompts | Personality constraints applied to tool outputs | `personality_system_prompt` from `llm_module/system_prompts.py` |
| LLM Models | Model selection for tool-specific inference | Configured in individual tool files (e.g., `tool_model`, `chat_model`) |
| Utility Functions | Common operations like response splitting | `split_response()` from `utility_scripts/utility.py` |

**Sources:** [SAM/tools/weather_search/weather_tool.py:7-16](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L7-L16), [SAM/llm_module/system_prompts.py:1-76](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L1-L76), [SAM/utility_scripts/system_logging.py:21-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/system_logging.py#L21-L35)

## Tool-Specific Models

Different tools may use specialized LLM models optimized for their tasks:

```mermaid
graph LR
    WeatherTool["weather_search()"]
    TTSTool["TTS Tool"]
    VisionTool["Vision Tool"]
    
    WeatherTool --> ToolModel["tool_model<br/>'huihui_ai/llama3.2-abliterate'<br/>Function calling"]
    WeatherTool --> ChatModel["chat_model<br/>'SAM-deepseek-r1'<br/>Response generation"]
    
    VisionTool --> VisionModel["VISION_MODEL<br/>'qwen3-vl'<br/>Image processing"]
    
    TTSTool --> ElevenLabsAPI["ElevenLabs API<br/>External service"]
    
    style WeatherTool fill:#f9f9f9,stroke:#333,stroke-width:2px
    style TTSTool fill:#f9f9f9,stroke:#333,stroke-width:2px
    style VisionTool fill:#f9f9f9,stroke:#333,stroke-width:2px
```

The weather tool uses a **two-model architecture** [SAM/tools/weather_search/weather_tool.py:15-16](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L15-L16):
- `tool_model`: Llama 3.2 variant for function calling and parameter extraction
- `chat_model`: DeepSeek R1 for natural language response generation

**Sources:** [SAM/tools/weather_search/weather_tool.py:15-16](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/weather_search/weather_tool.py#L15-L16)

---
