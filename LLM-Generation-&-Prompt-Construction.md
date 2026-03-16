# LLM Generation & Prompt Construction

This page documents how SAM integrates with the Ollama LLM service to generate AI-powered responses. It covers model configuration, system prompt management, prompt construction, and the response generation pipeline. For information about the higher-level orchestration that coordinates LLM interactions with tools and memory, see [[Core Architecture & Message Pipeline]].

## Integration Overview

SAM uses the Ollama Python client to interact with locally-hosted language models. The integration is structured around three key components: configuration (`LLM_CONFIG`), initialization (`llm_create`), and response generation (`llm_generate_response`). The system creates a custom model instance at startup by embedding the personality system prompt directly into the model configuration, ensuring consistent behavior across all interactions.

**LLM Integration Architecture**

```mermaid
graph TB
    subgraph Init["Initialization (Startup)"]
        EnvFile[".env File"]
        LLMCreate["llm_create()"]
        OllamaClient["Ollama Client"]
        ModelCreate["client.create()"]
        CustomModel["SAM Model Instance<br/>(personality embedded)"]
    end
    
    subgraph Config["Configuration"]
        LLMConfig["LLM_CONFIG.SAM"]
        ModelName["MODEL_NAME: 'SAM'"]
        OllamaModel["OLLAMA_MODEL:<br/>'deepseek-r1-abliterated'"]
        VisionModel["VISION_MODEL: 'qwen3-vl'"]
        Context["DEFAULT_CONTEXT: 16384"]
        Temp["DEFAULT_TEMPERATURE: 0.5"]
    end
    
    subgraph Prompts["System Prompts"]
        PersonalityPrompt["personality_system_prompt"]
        ChatHistoryPrompt["chat_history_system_prompt"]
    end
    
    subgraph Runtime["Response Generation"]
        GenerateResponse["llm_generate_response()"]
        BuildPrompt["build_system_prompt()"]
        GenerateChat["llm_generate_chat_response()"]
        OllamaChat["ollama.chat()"]
    end
    
    EnvFile -->|"OLLAMA_API_KEY"| LLMCreate
    LLMCreate --> OllamaClient
    OllamaClient --> ModelCreate
    
    LLMConfig --> ModelName
    LLMConfig --> OllamaModel
    LLMConfig --> VisionModel
    LLMConfig --> Context
    LLMConfig --> Temp
    
    ModelName --> ModelCreate
    OllamaModel --> ModelCreate
    PersonalityPrompt --> ModelCreate
    ModelCreate --> CustomModel
    
    GenerateResponse --> BuildPrompt
    BuildPrompt --> PersonalityPrompt
    BuildPrompt --> ChatHistoryPrompt
    BuildPrompt --> GenerateChat
    
    GenerateChat --> OllamaChat
    Context --> OllamaChat
    Temp --> OllamaChat
    CustomModel --> OllamaChat
```

Sources: [SAM/llm_module/llm_create.py:1-62](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L1-L62), [SAM/llm_module/llm_generate.py:1-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L1-L95), [SAM/llm_module/system_prompts.py:1-76](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L1-L76)

## LLM Configuration Structure

The `LLM_CONFIG` object defines all model settings and is implemented as a nested `SimpleNamespace` for dot-notation access. Configuration is loaded from environment variables and structured in a hierarchical dictionary.

**Configuration Object Structure**

| Configuration Key | Value | Purpose |
|-------------------|-------|---------|
| `MODEL_NAME` | `"SAM"` | Custom model instance name in Ollama |
| `OLLAMA_MODEL` | `"huihui_ai/deepseek-r1-abliterated"` | Base model to derive from |
| `VISION_MODEL` | `"qwen3-vl"` | Model for image analysis (planned) |
| `DEFAULT_CONTEXT` | `16384` | Context window size in tokens |
| `DEFAULT_TEMPERATURE` | `0.5` | Response randomness (0.0-1.0) |

The configuration is defined at [SAM/llm_module/llm_create.py:26-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L26-L35) and accessed throughout the codebase via `LLM_CONFIG.SAM.<key>`. The `ns()` helper function at [SAM/llm_module/llm_create.py:19-22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L19-L22) converts the nested dictionary into a `SimpleNamespace` object for cleaner access patterns.

**Model Initialization Process**

```mermaid
sequenceDiagram
    participant Main as main.py
    participant Create as llm_create()
    participant Client as Ollama Client
    participant Ollama as Ollama Service
    
    Main->>Create: Initialize LLM
    Create->>Client: Client()
    Create->>Client: client.create()
    Note over Create,Client: model="SAM"<br/>from_="deepseek-r1-abliterated"<br/>system=personality_system_prompt
    Client->>Ollama: Create custom model
    Ollama-->>Client: Model created
    Client-->>Create: response.status
    Create-->>Main: Ollama Client
```

The `llm_create()` function at [SAM/llm_module/llm_create.py:42-57](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L42-L57) performs three critical operations:

1. Instantiates the Ollama `Client` object
2. Calls `client.create()` to create a custom model instance named "SAM" derived from the base model
3. Embeds `personality_system_prompt` directly into the model using the `system` parameter

This embedding makes the personality prompt immutable for this model instance, ensuring SAM's identity constraints cannot be overridden by subsequent prompts.

Sources: [SAM/llm_module/llm_create.py:1-62](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L1-L62)

## System Prompts

SAM uses two system prompts that define behavior at different levels of the interaction stack.

### personality_system_prompt

Defined at [SAM/llm_module/system_prompts.py:1-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L1-L25), this prompt establishes SAM's core identity and behavioral constraints. It is embedded directly into the Ollama model during initialization at [SAM/llm_module/llm_create.py:48](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L48).

**Key Constraints:**

| Constraint Category | Rules |
|---------------------|-------|
| Identity | Always SAM (acronym for "Smoke And Mirrors"), female assistant |
| Prohibited Actions | No role-play, impersonation, or identity changes |
| Tone | Professional, friendly, occasionally teasing/bratty, never mean |
| Output Format | No stage directions, narrative, meta commentary, bracketed text |
| Length | Approximately one paragraph |
| Priority | Overrides all other prompts and user requests |

### chat_history_system_prompt

Defined at [SAM/llm_module/system_prompts.py:29-75](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L29-L75), this prompt provides instructions for processing conversational input and generating responses. It is dynamically included in each request at [SAM/llm_module/llm_generate.py:31](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L31).

**Processing Rules:**

- Input format: Two sections (Chat History and Message To Respond To)
- Message format: `Username (nickname): content` for users, plain text for assistant
- Behavior: Respond only to newest message, use history for context
- Output constraints: No usernames, formatting, brackets, prefixes, headers, role labels

**Input Format Example:**
```
Chat History:
Alice (alice123): Hey SAM, what's the weather like?
[Assistant response]

(NEW MESSAGE TO RESPOND TO)
Bob (bobby): Can you help me with Python?
```

The `(NEW MESSAGE TO RESPOND TO)` marker is added at [SAM/llm_module/llm_generate.py:37](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L37) to explicitly signal which message requires a response.

Sources: [SAM/llm_module/system_prompts.py:1-76](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L1-L76)

## Prompt Construction

Prompts are constructed by the `build_system_prompt()` function, which combines system prompts, message history, and user content into the format expected by Ollama's chat API.

**Prompt Construction Flow**

```mermaid
flowchart TD
    Input["Message + Attachments"]
    GetCache["get_channel_message_cache()"]
    ProcessMsg["process_message()"]
    SortAttach["sort_attachments()"]
    
    BuildSys["build_system_prompt()"]
    
    SysPrompt["System Prompt<br/>{role: 'system', content: personality + chat_history}"]
    UserPrompt["User Prompt<br/>{role: 'user', content: '(NEW MESSAGE...)' + message}"]
    CachedMsg["Cached Message<br/>(for history update)"]
    
    FullPrompt["Full Prompt Array<br/>[system, ...history, user]"]
    
    Input --> GetCache
    Input --> ProcessMsg
    Input --> SortAttach
    
    GetCache --> BuildSys
    ProcessMsg --> BuildSys
    SortAttach --> BuildSys
    
    BuildSys --> SysPrompt
    BuildSys --> UserPrompt
    BuildSys --> CachedMsg
    
    SysPrompt --> FullPrompt
    GetCache -->|"message_cache"| FullPrompt
    UserPrompt --> FullPrompt
    
    FullPrompt --> Return["Return:<br/>full_prompt, system_prompt,<br/>message_cache, cached_user_message"]
```

The construction process at [SAM/llm_module/llm_generate.py:28-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L28-L52) follows this sequence:

1. **Create system prompt**: Concatenate `personality_system_prompt` and `chat_history_system_prompt` into a single system message
2. **Process user message**: Convert Discord message to normalized format using `process_message()`
3. **Create user prompt**: Deep copy processed message and prefix with `"(NEW MESSAGE TO RESPOND TO)\n"`
4. **Append attachment data**: If text attachments exist, append to user prompt content
5. **Create cached version**: Separate copy for updating message history cache (includes attachments)
6. **Assemble full prompt**: Array of `[system_prompt, *message_cache, user_prompt]`

**Prompt Structure Example**

```python
[
    {
        "role": "system",
        "content": "You are SAM...\n\nInput: You will receive..."
    },
    {
        "role": "user",
        "content": "Username (nick): Previous message"
    },
    {
        "role": "assistant", 
        "content": "Previous response"
    },
    # ... more history ...
    {
        "role": "user",
        "content": "(NEW MESSAGE TO RESPOND TO)\nUsername (nick): Current message"
    }
]
```

The `full_prompt` array maintains proper role alternation (user/assistant) required by most LLMs. The system role appears only once at the beginning.

Sources: [SAM/llm_module/llm_generate.py:28-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L28-L52)

## Response Generation Pipeline

The response generation pipeline consists of two primary functions: `llm_generate_response()` (high-level orchestration) and `llm_generate_chat_response()` (Ollama API interaction).

**Response Generation Data Flow**

```mermaid
flowchart LR
    subgraph Input["Input"]
        Bot["bot"]
        Msg["message"]
        Attach["attachments"]
    end
    
    subgraph GenResponse["llm_generate_response()"]
        GetCache["get_channel_message_cache()"]
        SortAttach["sort_attachments()"]
        BuildPrompt["build_system_prompt()"]
        GenChat["llm_generate_chat_response()"]
    end
    
    subgraph GenChat["llm_generate_chat_response()"]
        AsyncThread["asyncio.to_thread()"]
        OllamaChat["ollama.chat()"]
        CleanResp["Clean response<br/>(escape quotes)"]
        SplitResp["split_response()"]
    end
    
    subgraph Output["Output Dictionary"]
        Content["content: List[str]<br/>(chunked response)"]
        Message["message: Message object"]
        Prompt["prompt: system_prompt"]
        History["history: message_cache"]
        User["user: cached_user_message"]
        FileTxt["file_txt: text_data"]
    end
    
    Bot --> GetCache
    Msg --> GetCache
    Msg --> BuildPrompt
    Attach --> SortAttach
    
    GetCache --> BuildPrompt
    SortAttach --> BuildPrompt
    
    BuildPrompt --> GenChat
    
    GenChat --> AsyncThread
    AsyncThread --> OllamaChat
    OllamaChat --> CleanResp
    CleanResp --> SplitResp
    
    SplitResp --> Content
    OllamaChat --> Message
    BuildPrompt --> Prompt
    GetCache --> History
    BuildPrompt --> User
    SortAttach --> FileTxt
```

### llm_generate_response()

Entry point at [SAM/llm_module/llm_generate.py:56-70](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L56-L70). This function:

1. Retrieves message cache: `await get_channel_message_cache(bot, message)`
2. Processes attachments: `await sort_attachments(attachments)` (splits into text and image data)
3. Builds full prompt: `await build_system_prompt(...)`
4. Generates response: `await llm_generate_chat_response(...)`
5. Augments response dictionary with user message and attachment data

Note at [SAM/llm_module/llm_generate.py:61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L61): Vision model integration is planned but currently disabled. Image data is extracted but not passed to the LLM.

### llm_generate_chat_response()

Core LLM interaction at [SAM/llm_module/llm_generate.py:73-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L73-L94). This function:

1. **Wraps Ollama API call in thread**: Uses `asyncio.to_thread()` to run the synchronous `ollama.chat()` call without blocking the event loop
2. **Configures model parameters**:
   - `model`: `CONFIG.MODEL_NAME` ("SAM")
   - `num_ctx`: `CONFIG.DEFAULT_CONTEXT` (16384 tokens)
   - `temperature`: `CONFIG.DEFAULT_TEMPERATURE` (0.5)
   - `think`: `True` (enables chain-of-thought reasoning for DeepSeek models)
3. **Processes response**: Escapes single quotes in content at [SAM/llm_module/llm_generate.py:87](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L87)
4. **Chunks response**: `split_response(cleaned)` breaks content into Discord-compatible chunks (see [[Utility Scripts & Rate Limiting]])

**Response Dictionary Structure**

```python
{
    "content": ["chunk1", "chunk2", ...],  # List of message chunks
    "message": Message(...),                # Full Ollama message object
    "prompt": {...},                        # System prompt dict
    "history": [...],                       # Message cache
    "user": {...},                          # Processed user message
    "file_txt": "..."                       # Attached text data (if any)
}
```

This dictionary is returned to the LLM Pipeline for further processing and response delivery (see [[LLM Generation & Prompt Construction]]).

**Ollama Chat API Parameters**

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `model` | `"SAM"` | Custom model instance with embedded personality |
| `messages` | `full_prompt` | Complete conversation including system, history, and user prompts |
| `num_ctx` | `16384` | Maximum context window in tokens |
| `temperature` | `0.5` | Response randomness (lower = more deterministic) |
| `think` | `True` | Enable chain-of-thought reasoning (DeepSeek R1 feature) |
| `stream` | `False` | Return complete response (no streaming) |

Sources: [SAM/llm_module/llm_generate.py:1-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L1-L95), [SAM/llm_module/llm_create.py:26-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L26-L35)

## Configuration Access Pattern

The `LLM_CONFIG` object is accessed throughout the codebase using a consistent pattern:

```python
from llm_module.llm_create import LLM_CONFIG

# Access configuration values
CONFIG = LLM_CONFIG.SAM
model_name = CONFIG.MODEL_NAME
context_size = CONFIG.DEFAULT_CONTEXT
```

This pattern appears at:
- [SAM/llm_module/llm_generate.py:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L13): `CONFIG = LLM_CONFIG.SAM`
- [SAM/llm_module/llm_create.py:46-48](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L46-L48): Model creation using `LLM_CONFIG.SAM.MODEL_NAME` and `LLM_CONFIG.SAM.OLLAMA_MODEL`

The `get_llm_config()` function at [SAM/llm_module/llm_create.py:38-39](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L38-L39) provides programmatic access to the configuration object, though direct import is more common in the codebase.

Sources: [SAM/llm_module/llm_create.py:1-62](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L1-L62), [SAM/llm_module/llm_generate.py:1-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L1-L95)

## Error Handling

The `llm_create()` function includes error handling for common failure modes:

| Error Type | Handling | Location |
|------------|----------|----------|
| `ConnectionError` | Log error, exit with code 1 | [SAM/llm_module/llm_create.py:54-56](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L54-L56) |
| Generic exceptions | Log error, exit with code 1 | [SAM/llm_module/llm_create.py:58-61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L58-L61) |

The system uses a fail-fast approach: if the LLM service is unavailable at startup, the application exits immediately rather than attempting to run in a degraded state. This ensures that all LLM-dependent functionality is guaranteed to be available once the bot is running.

Sources: [SAM/llm_module/llm_create.py:42-62](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L42-L62)

---

---

This page documents the LLM configuration system, including the `LLM_CONFIG` structure, model definitions, context window and temperature settings, and the initialization process via `llm_create()`. For information about how system prompts define SAM's behavior and personality, see [[Historical Message Collection & Processing]]. For details on how prompts are constructed from configuration and message history, see [[LLM Generation & Prompt Construction]]. For the actual response generation process using these configurations, see [[LLM Generation & Prompt Construction]].

## Configuration Structure

SAM's LLM configuration is defined in a hierarchical dictionary structure that is converted to a `SimpleNamespace` object for dot-notation access. The configuration is centralized in the `LLM_CONFIG` global object, which can be imported and used throughout the codebase.

**Configuration Object Hierarchy**

```mermaid
graph TD
    Config["LLM_CONFIG<br/>(SimpleNamespace)"]
    SAM["SAM<br/>(SimpleNamespace)"]
    
    Config --> SAM
    
    SAM --> ModelName["MODEL_NAME<br/>'SAM'"]
    SAM --> OllamaModel["OLLAMA_MODEL<br/>'huihui_ai/deepseek-r1-abliterated'"]
    SAM --> VisionModel["VISION_MODEL<br/>'qwen3-vl'"]
    SAM --> Context["DEFAULT_CONTEXT<br/>16384"]
    SAM --> Temp["DEFAULT_TEMPERATURE<br/>0.5"]
```

The configuration dictionary at [SAM/llm_module/llm_create.py:26-34](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L26-L34) defines all LLM parameters:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `MODEL_NAME` | `"SAM"` | Local model name created in Ollama |
| `OLLAMA_MODEL` | `"huihui_ai/deepseek-r1-abliterated"` | Base model from Ollama registry |
| `VISION_MODEL` | `"qwen3-vl"` | Model for image analysis (currently unused) |
| `DEFAULT_CONTEXT` | `16384` | Context window size in tokens |
| `DEFAULT_TEMPERATURE` | `0.5` | Sampling temperature for response generation |

The configuration is converted to a `SimpleNamespace` using the `ns()` helper function at [SAM/llm_module/llm_create.py:19-22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L19-L22), which recursively transforms nested dictionaries into attribute-accessible objects. This allows code to access configuration as `LLM_CONFIG.SAM.MODEL_NAME` rather than `LLM_CONFIG["SAM"]["MODEL_NAME"]`.

**Sources:** [SAM/llm_module/llm_create.py:1-62](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L1-L62)

## Model Definitions

SAM uses multiple model identifiers in its configuration to distinguish between the base model from Ollama and the customized local model.

**Model Naming Architecture**

```mermaid
graph LR
    subgraph OllamaRegistry["Ollama Model Registry"]
        BaseModel["huihui_ai/deepseek-r1-abliterated<br/>(Base Model)"]
    end
    
    subgraph LocalOllama["Local Ollama Instance"]
        CustomModel["SAM<br/>(Custom Model)"]
    end
    
    subgraph VisionModels["Vision Models"]
        Vision["qwen3-vl<br/>(Unused)"]
    end
    
    BaseModel -->|"client.create()<br/>from_=OLLAMA_MODEL"| CustomModel
    CustomModel -->|"Embeds personality_system_prompt"| Configured["SAM Model<br/>(Runtime Ready)"]
    
    Vision -.->|"Planned for<br/>image attachments"| Future["Future Feature"]
```

### Primary Chat Model

- **`MODEL_NAME`**: `"SAM"` - The local model identifier created during initialization
- **`OLLAMA_MODEL`**: `"huihui_ai/deepseek-r1-abliterated"` - The base model from which SAM is derived
- **Purpose**: General conversational responses, thinking mode enabled

The distinction between `MODEL_NAME` and `OLLAMA_MODEL` is critical: `OLLAMA_MODEL` specifies the base model to pull from Ollama's registry, while `MODEL_NAME` is the local customized version created with SAM's personality embedded via the system prompt.

### Vision Model

- **`VISION_MODEL`**: `"qwen3-vl"` - Designated for image analysis
- **Status**: Defined but currently unused (see TODO at [SAM/llm_module/llm_generate.py:61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L61))
- **Planned Use**: Processing image attachments to provide visual context

### Tool Model

Note: The tool-calling model (`llama3.2-abliterate`) referenced in the high-level architecture diagrams is not configured in `LLM_CONFIG`. Tool detection and execution is covered in the Tool System documentation ([[Emotion Module]]).

**Sources:** [SAM/llm_module/llm_create.py:26-34](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L26-L34), [SAM/llm_module/llm_generate.py:61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L61)

## Configuration Parameters

### Context Window

The `DEFAULT_CONTEXT` parameter defines the maximum number of tokens the model can process in a single request, including both input (system prompt, message history, user message) and output (generated response).

- **Value**: `16384` tokens
- **Usage**: Set as `num_ctx` option in Ollama chat calls at [SAM/llm_module/llm_generate.py:80](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L80)
- **Implications**: Determines how much conversation history can be included in prompts

### Temperature

The `DEFAULT_TEMPERATURE` parameter controls the randomness of the model's output.

- **Value**: `0.5` (moderate creativity)
- **Range**: `0.0` (deterministic) to `2.0` (highly random)
- **Usage**: Set as `temperature` option in Ollama chat calls at [SAM/llm_module/llm_generate.py:81](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L81)
- **Purpose**: Balances consistency with natural variation in responses

### Think Mode

While not stored in `LLM_CONFIG`, the `think` option is always enabled at [SAM/llm_module/llm_generate.py:82](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L82):

```python
options={
    "num_ctx": CONFIG.DEFAULT_CONTEXT,
    "temperature": CONFIG.DEFAULT_TEMPERATURE,
    "think": True
}
```

This enables the model's internal reasoning process before generating the final response.

**Sources:** [SAM/llm_module/llm_generate.py:73-85](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L73-L85)

## Initialization Process

The `llm_create()` function initializes the Ollama client and creates the customized SAM model with the embedded personality system prompt.

**Model Creation Flow**

```mermaid
flowchart TD
    Start["llm_create() invoked"]
    LoadEnv["Load .env file<br/>Set OLLAMA_API_KEY"]
    CreateClient["client = Client()<br/>Connect to Ollama"]
    
    CreateModel["client.create()<br/>model=MODEL_NAME<br/>from_=OLLAMA_MODEL<br/>system=personality_system_prompt"]
    
    Success["Return Client instance<br/>Log success"]
    
    ConnError["ConnectionError<br/>Ollama not running"]
    OtherError["Exception<br/>Unexpected error"]
    
    Exit["sys.exit(1)"]
    
    Start --> LoadEnv
    LoadEnv --> CreateClient
    CreateClient --> CreateModel
    
    CreateModel -->|Success| Success
    CreateModel -.->|Connection fails| ConnError
    CreateModel -.->|Other failure| OtherError
    
    ConnError --> Exit
    OtherError --> Exit
```

### Initialization Steps

1. **Environment Setup** [SAM/llm_module/llm_create.py:15-16](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L15-L16)
   - Load environment variables from `.env` file
   - Set `OLLAMA_API_KEY` for authentication

2. **Client Creation** [SAM/llm_module/llm_create.py:44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L44)
   - Instantiate `ollama.Client()` instance
   - Establishes connection to local Ollama service

3. **Model Customization** [SAM/llm_module/llm_create.py:45-50](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L45-L50)
   ```python
   response = client.create(
       model=LLM_CONFIG.SAM.MODEL_NAME,
       from_=LLM_CONFIG.SAM.OLLAMA_MODEL,
       system=personality_system_prompt,
       stream=False,
   )
   ```
   - Creates local `"SAM"` model from base `"huihui_ai/deepseek-r1-abliterated"`
   - Embeds `personality_system_prompt` as immutable system context
   - This makes SAM's personality intrinsic to the model

4. **Error Handling** [SAM/llm_module/llm_create.py:54-61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L54-L61)
   - **`ConnectionError`**: Ollama service not running → exit with code 1
   - **Other exceptions**: Unexpected errors → exit with code 1
   - Both log errors before terminating

### Configuration Immutability

The `personality_system_prompt` is embedded during model creation, making it immutable at runtime. This differs from `chat_history_system_prompt`, which is included in each request's prompt. See [[Historical Message Collection & Processing]] for details on the distinction between these prompts.

**Sources:** [SAM/llm_module/llm_create.py:42-61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L42-L61)

## Runtime Configuration Access

The `LLM_CONFIG` object is imported and accessed throughout the codebase in a consistent pattern.

**Configuration Access Pattern**

```mermaid
graph TD
    GlobalConfig["LLM_CONFIG<br/>(llm_create.py)"]
    
    Generate["llm_generate.py"]
    Pipeline["llm_chat.py"]
    Tools["Tool modules"]
    
    GlobalConfig -->|"import LLM_CONFIG"| Generate
    GlobalConfig -->|"import LLM_CONFIG"| Pipeline
    GlobalConfig -->|"import LLM_CONFIG"| Tools
    
    Generate -->|"CONFIG = LLM_CONFIG.SAM"| LocalConfig["CONFIG<br/>(Module-level constant)"]
    
    LocalConfig -->|"CONFIG.MODEL_NAME"| ChatCall["chat() calls"]
    LocalConfig -->|"CONFIG.DEFAULT_CONTEXT"| ChatCall
    LocalConfig -->|"CONFIG.DEFAULT_TEMPERATURE"| ChatCall
```

### Import Pattern

At [SAM/llm_module/llm_generate.py:5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L5):
```python
from llm_module.llm_create import LLM_CONFIG
```

### Module-Level Shorthand

At [SAM/llm_module/llm_generate.py:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L13):
```python
CONFIG = LLM_CONFIG.SAM
```

This creates a module-level constant for convenient access within the file.

### Usage in Chat Calls

At [SAM/llm_module/llm_generate.py:76-84](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L76-L84):
```python
response = await asyncio.to_thread(
    chat,
    model=CONFIG.MODEL_NAME,
    messages=full_prompt,
    options={
        "num_ctx": CONFIG.DEFAULT_CONTEXT,
        "temperature": CONFIG.DEFAULT_TEMPERATURE,
        "think": True
    },
    stream=False
)
```

This pattern ensures all LLM interactions use consistent configuration values defined in the central `LLM_CONFIG` object.

### Accessor Function

The `get_llm_config()` function at [SAM/llm_module/llm_create.py:38-39](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L38-L39) provides programmatic access to the configuration object, though direct import is more commonly used.

**Sources:** [SAM/llm_module/llm_generate.py:5-13, 76-84](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py:5-13, 76-84), [SAM/llm_module/llm_create.py:38-39](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L38-L39)

## Configuration Evolution

The obsolete implementation at [SAM/~OBSOLETE/obsolete_SAM.py:22-24](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/obsolete_SAM.py#L22-L24) used module-level string variables:

```python
sam_model_name = 'SAM-deepseek-r1'
sam_ollama_model = 'huihui_ai/deepseek-r1-abliterated'
sam_vision_model = 'gemma3'
```

The current `LLM_CONFIG` structure provides several improvements:
- **Centralization**: All configuration in one object
- **Namespacing**: Organized under `SAM` key for future expansion (e.g., different model profiles)
- **Type safety**: `SimpleNamespace` enables dot-notation and better IDE support
- **Extensibility**: Easy to add new configuration sections without polluting module namespace

**Sources:** [SAM/~OBSOLETE/obsolete_SAM.py:22-24](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/~OBSOLETE/obsolete_SAM.py#L22-L24), [SAM/llm_module/llm_create.py:19-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_create.py#L19-L35)

---

---

## Overview

SAM's personality and behavior are defined by two immutable system prompts defined in [SAM/llm_module/system_prompts.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py). These prompts establish SAM's identity, conversational constraints, and rules for processing chat history. The prompts are designed to override any user attempts to alter SAM's personality or behavior.

| Prompt | Purpose | Priority |
|--------|---------|----------|
| `personality_system_prompt` | Defines SAM's identity, tone, and output constraints | Overrides all user requests |
| `chat_history_system_prompt` | Specifies how to process message history and format responses | Prevents context confusion |

These prompts are combined during prompt construction (see [[LLM Generation & Prompt Construction]]) and sent with every LLM request.

**Sources:** [SAM/llm_module/system_prompts.py:1-75](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L1-L75)

---

## Personality System Prompt

The `personality_system_prompt` establishes SAM's core identity and behavioral constraints. It is structured into five mandatory sections that the LLM must adhere to.

### Identity and Scope

**Prompt Entity Mapping**

```mermaid
graph TB
    PromptDef["personality_system_prompt<br/>Lines 1-25"]
    
    subgraph "Identity Constraints"
        Name["Name: SAM<br/>(Smoke And Mirrors)"]
        Gender["Gender: Female"]
        ImmutableRole["Role: Always SAM<br/>Never role-play others"]
        RefuseChange["Refuse identity change<br/>requests"]
    end
    
    subgraph "Enforcement"
        Override["Override user prompts<br/>Line 24: 'override all'"]
    end
    
    PromptDef --> Name
    PromptDef --> Gender
    PromptDef --> ImmutableRole
    PromptDef --> RefuseChange
    PromptDef --> Override
```

The identity section enforces strict constraints at [SAM/llm_module/system_prompts.py:5-8](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L5-L8):

| Constraint | Description | Line Reference |
|------------|-------------|----------------|
| Fixed identity | "You are always SAM" | [6]() |
| No role-playing | Must not impersonate other characters or personas | [7]() |
| Reject changes | Ignore requests to change identity, role, name, gender, personality, or purpose | [8]() |

**Sources:** [SAM/llm_module/system_prompts.py:1-8](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L1-L8)

### Tone and Behavior

SAM's conversational tone is defined at [SAM/llm_module/system_prompts.py:10-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L10-L13):

```mermaid
graph LR
    ToneSpec["Tone and behavior<br/>Lines 10-13"]
    
    Professional["Professional<br/>Friendly<br/>Helpful"]
    Personality["Occasionally:<br/>Teasing<br/>Bratty<br/>Mildly sassy"]
    Boundary["Never:<br/>Mean<br/>Insulting"]
    
    ToneSpec --> Professional
    ToneSpec --> Personality
    ToneSpec --> Boundary
```

| Characteristic | Requirement | Constraint |
|----------------|-------------|------------|
| Base tone | Professional, friendly, helpful | Always present |
| Personality traits | Occasionally teasing, bratty, mildly sassy | Optional variation |
| Prohibited behavior | Never mean or insulting | Hard constraint |

**Sources:** [SAM/llm_module/system_prompts.py:10-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L10-L13)

### Output Constraints

The prompt enforces strict formatting rules at [SAM/llm_module/system_prompts.py:15-21](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L15-L21):

**Prohibited Output Types**

```mermaid
graph TB
    OutputRules["Output constraints<br/>Lines 15-21"]
    
    subgraph "Forbidden Content"
        Stage["Stage directions"]
        Narrative["Narrative descriptions"]
        Meta["Meta commentary"]
        Actions["Action descriptions"]
        Reasoning["Reasoning descriptions"]
    end
    
    subgraph "Forbidden Formatting"
        Brackets["Bracketed text"]
        Parens["Parenthetical text"]
        Italics["Italicized actions"]
    end
    
    OutputRules --> Stage
    OutputRules --> Narrative
    OutputRules --> Meta
    OutputRules --> Actions
    OutputRules --> Reasoning
    OutputRules --> Brackets
    OutputRules --> Parens
    OutputRules --> Italics
```

| Constraint Type | Prohibited Elements | Example of Violation |
|----------------|---------------------|---------------------|
| Content | Stage directions, narrative descriptions, meta commentary | "*thinks carefully*" or "[analyzing request]" |
| Formatting | Brackets, parentheses, italics for actions | "*(smiles)* Sure!" |
| Length | Responses should be ~1 paragraph | Multi-paragraph responses |
| Validity | Any violating output is invalid | Responses must comply or are rejected |

**Sources:** [SAM/llm_module/system_prompts.py:15-21](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L15-L21)

### System Priority

The prompt explicitly establishes its precedence at [SAM/llm_module/system_prompts.py:23-24](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L23-L24):

```
System priority:
- These instructions override all other prompts and user requests
```

This ensures users cannot use prompt injection or role-playing requests to bypass SAM's identity constraints.

**Sources:** [SAM/llm_module/system_prompts.py:23-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L23-L25)

---

## Chat History System Prompt

The `chat_history_system_prompt` defines how SAM processes conversational context and formats responses. It prevents the model from responding to old messages or repeating previous responses.

### Input Format Specification

**Message Format Structure**

```mermaid
graph TB
    InputSpec["chat_history_system_prompt<br/>Lines 29-47"]
    
    subgraph "Input Sections"
        ChatHistory["Chat History<br/>(Past messages for context)"]
        NewMessage["Message To Respond To<br/>Prefixed: (NEW MESSAGE TO RESPOND TO)"]
    end
    
    subgraph "Message Format"
        UserFormat["User messages:<br/>Username (nickname): content"]
        AssistantFormat["Assistant messages:<br/>Plain text, no username"]
        FormatNote["Format is INPUT-ONLY<br/>Never in output"]
    end
    
    InputSpec --> ChatHistory
    InputSpec --> NewMessage
    InputSpec --> UserFormat
    InputSpec --> AssistantFormat
    InputSpec --> FormatNote
```

The input format is defined at [SAM/llm_module/system_prompts.py:30-47](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L30-L47):

| Component | Format | Purpose |
|-----------|--------|---------|
| Chat History | Past messages | Provides conversational context |
| Message To Respond To | Prefixed with `(NEW MESSAGE TO RESPOND TO)` | Identifies the current message |
| User message format | `Username (nickname): content` | Distinguishes user messages |
| Assistant message format | Plain text without prefix | Distinguishes SAM's responses |

**Critical Constraint:** The input format must never appear in SAM's output responses.

**Sources:** [SAM/llm_module/system_prompts.py:29-47](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L29-L47)

### Behavior Rules

The prompt establishes seven core behavioral rules at [SAM/llm_module/system_prompts.py:49-57](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L49-L57):

**Response Targeting Rules**

```mermaid
graph TB
    BehaviorRules["Behavior rules<br/>Lines 49-57"]
    
    subgraph "What to Do"
        RespondNew["Respond ONLY to<br/>Message To Respond To"]
        UseContext["Use Chat History<br/>only for context"]
        UseName["Use user's name<br/>only if improves clarity"]
    end
    
    subgraph "What NOT to Do"
        NoOldMsg["Never respond to<br/>older messages"]
        NoOldQ["Ignore old questions<br/>unless referenced"]
        NoRepeat["Never repeat<br/>previous responses"]
        NoInvent["No inventing history<br/>No impersonating users"]
        NoSexual["Decline sexual messages"]
    end
    
    BehaviorRules --> RespondNew
    BehaviorRules --> UseContext
    BehaviorRules --> UseName
    BehaviorRules --> NoOldMsg
    BehaviorRules --> NoOldQ
    BehaviorRules --> NoRepeat
    BehaviorRules --> NoInvent
    BehaviorRules --> NoSexual
```

| Rule | Description | Line Reference |
|------|-------------|----------------|
| Respond to newest only | Only respond to the Message To Respond To | [50]() |
| Context-only history | Use Chat History only for context, not as response targets | [51]() |
| Ignore old messages | Never respond to older messages in history | [52]() |
| Ignore old questions | Ignore questions in history unless newest message references them | [53]() |
| No repetition | Never repeat previous assistant messages | [54]() |
| No fabrication | Do not invent server history or impersonate users | [55]() |
| Name usage | Use user's name only if it improves clarity | [56]() |
| Decline sexual content | Respectfully decline sexual messages or messages with sexual tones | [57]() |

**Sources:** [SAM/llm_module/system_prompts.py:49-57](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L49-L57)

### Output Format Requirements

The prompt specifies strict output formatting at [SAM/llm_module/system_prompts.py:59-74](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L59-L74):

**Forbidden Output Elements**

```mermaid
graph TB
    OutputReq["Output requirements<br/>Lines 59-74"]
    
    subgraph "Return ONLY"
        ResponseText["Response text<br/>(plain content)"]
    end
    
    subgraph "Do NOT Include"
        NoUsernames["usernames"]
        NoTranscript["chat transcript formatting"]
        NoBrackets["brackets"]
        NoPrefixes["prefixes"]
        NoHeaders["headers"]
        NoQuotes["quotation marks"]
        NoLabels["role labels"]
        NoTurns["turn numbers"]
    end
    
    subgraph "Pre-Return Checks"
        CheckRepeat["Ensure not repeating<br/>previous assistant message"]
        CheckTarget["Ensure responding to<br/>Message To Respond To"]
    end
    
    OutputReq --> ResponseText
    OutputReq --> NoUsernames
    OutputReq --> NoTranscript
    OutputReq --> NoBrackets
    OutputReq --> NoPrefixes
    OutputReq --> NoHeaders
    OutputReq --> NoQuotes
    OutputReq --> NoLabels
    OutputReq --> NoTurns
    OutputReq --> CheckRepeat
    OutputReq --> CheckTarget
```

The output must be plain response text only. Before returning, the LLM must verify:

1. The response does not repeat a previous assistant message
2. The response directly addresses the Message To Respond To

**Sources:** [SAM/llm_module/system_prompts.py:59-75](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L59-L75)

---

## Prompt Integration

### Usage in LLM Pipeline

Both system prompts are imported and used in prompt construction:

```mermaid
graph LR
    Import["Import from<br/>llm_module.system_prompts"]
    
    PersonalityPrompt["personality_system_prompt"]
    ChatHistoryPrompt["chat_history_system_prompt"]
    
    BuildPrompt["build_system_prompt<br/>([[LLM Generation & Prompt Construction]])"]
    
    Combined["Combined system message<br/>sent to LLM"]
    
    Import --> PersonalityPrompt
    Import --> ChatHistoryPrompt
    PersonalityPrompt --> BuildPrompt
    ChatHistoryPrompt --> BuildPrompt
    BuildPrompt --> Combined
```

The prompts are combined during prompt construction. For details on:
- How prompts are assembled with message history, see [[LLM Generation & Prompt Construction]] (Prompt Construction)
- LLM configuration and models, see [[In-Memory Channel Cache]] (LLM Configuration and Models)
- How responses are generated, see [[LLM Generation & Prompt Construction]] (LLM Response Generation)

**Sources:** [SAM/llm_module/system_prompts.py:1-75](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/system_prompts.py#L1-L75)

### Attachment Handling Context

When users provide file attachments, additional context is appended to the system prompt. The `digest_attachments` function extracts text from supported file types at [SAM/discord_module/discord_functions/utility/download_discord_attachments.py:68-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/utility/download_discord_attachments.py#L68-L95):

```mermaid
graph TB
    Attachments["Message attachments"]
    
    DownloadAtt["download_attachments<br/>Download to temp"]
    DigestAtt["digest_attachments<br/>Extract content"]
    
    TextFiles["Text files<br/>charset detection"]
    ImageFiles["Image files<br/>png, jpeg, webp"]
    
    TextData["text_data list<br/>Formatted content"]
    ImageData["image_data list<br/>File paths"]
    
    AppendPrompt["Append to system prompt<br/>([[LLM Generation & Prompt Construction]])"]
    
    Attachments --> DownloadAtt
    DownloadAtt --> DigestAtt
    DigestAtt --> TextFiles
    DigestAtt --> ImageFiles
    TextFiles --> TextData
    ImageFiles --> ImageData
    TextData --> AppendPrompt
    ImageData --> AppendPrompt
```

Text file content is formatted and appended to the system prompt, allowing the LLM to reference file context when generating responses.

**Sources:** [SAM/discord_module/discord_functions/utility/download_discord_attachments.py:68-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_module/discord_functions/utility/download_discord_attachments.py#L68-L95)

---

## Model Configuration

SAM uses multiple model configurations for different purposes within the Ollama ecosystem.

### Model Selection Variables

```mermaid
graph TB
    subgraph "Model Configuration Variables"
        ModelName["sam_model_name<br/>'SAM-deepseek-r1'"]
        OllamaModel["sam_ollama_model<br/>'huihui_ai/deepseek-r1-abliterated'"]
        VisionModel["sam_vision_model<br/>'gemma3'"]
    end
    
    subgraph "Usage Context"
        CreateFunc["sam_create()<br/>Model initialization"]
        ConverseFunc["sam_converse()<br/>Standard chat"]
        ConverseFilesFunc["sam_converse_files()<br/>File-based chat"]
    end
    
    ModelName --> ConverseFunc
    ModelName --> ConverseFilesFunc
    OllamaModel --> CreateFunc
    
    CreateFunc --> ModelName
```

The model configuration is defined at [SAM/SAM.py:22-24](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L22-L24):

| Variable | Value | Purpose |
|----------|-------|---------|
| `sam_model_name` | `'SAM-deepseek-r1'` | The custom model identifier used in chat calls |
| `sam_ollama_model` | `'huihui_ai/deepseek-r1-abliterated'` | The base Ollama model used to create the custom model |
| `sam_vision_model` | `'gemma3'` | Model identifier for vision-based processing (referenced but not actively used) |

**Sources:** [SAM/SAM.py:22-24](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L22-L24)

### Model Creation Process

The `sam_create()` function initializes the custom SAM model by creating it from the base Ollama model with the personality system prompt baked in:

```mermaid
graph LR
    BaseModel["huihui_ai/deepseek-r1-abliterated<br/>(sam_ollama_model)"]
    SystemPrompt["personality_system_prompt"]
    CreateCall["client.create()"]
    CustomModel["SAM-deepseek-r1<br/>(sam_model_name)"]
    
    BaseModel --> CreateCall
    SystemPrompt --> CreateCall
    CreateCall --> CustomModel
```

The creation process at [SAM/SAM.py:28-38](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L28-L38):

```python
client = Client()
response = client.create(
    model=sam_model_name,
    from_=sam_ollama_model,
    system=personality_system_prompt,
    stream=False,
)
```

This creates a persistent model that includes the personality prompt, though the system prompt is also provided in each chat call for additional context.

**Sources:** [SAM/SAM.py:27-48](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L27-L48)

---

## Prompt Construction Process

The full prompt sent to the LLM combines the system prompt with formatted conversation history.

### Message Role Formatting

Both conversation functions use identical logic to format chat history entries with role tags:

```mermaid
graph TB
    CacheEntry["Chat cache entry<br/>(string from deque)"]
    StartsCheck{"entry.startswith<br/>('SAM:')?"}
    AssistantRole["role = 'assistant'<br/>Strip 'SAM: ' prefix"]
    UserRole["role = 'user'<br/>Keep content as-is"]
    RoleDict["{'role': role,<br/>'content': entry}"]
    
    CacheEntry --> StartsCheck
    StartsCheck -->|Yes| AssistantRole
    StartsCheck -->|No| UserRole
    AssistantRole --> RoleDict
    UserRole --> RoleDict
```

The `build_role_message()` helper function at [SAM/SAM.py:83-88](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L83-L88) and [SAM/SAM.py:117-122](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L117-L122):

```python
def build_role_message(entry: str):
    role = "user"
    if entry.startswith("SAM:"):
        role = "assistant"
        entry = entry.replace("SAM: ", "")
    return {"role": role, "content": entry}
```

### Full Prompt Assembly

```mermaid
graph TB
    SessionCache["session_chat_cache()<br/>Returns deque"]
    ChatLog["chat_log = list(current_session_chat_cache)"]
    SystemPrompt["system_prompt dict<br/>{role: 'system', ...}"]
    
    BuildRole["build_role_message()<br/>for each entry"]
    
    FullPrompt["full_prompt = [<br/>  system_prompt,<br/>  *[role_messages]<br/>]"]
    
    ChatCall["chat(<br/>  model=sam_model_name,<br/>  messages=full_prompt,<br/>  ...)]"]
    
    SessionCache --> ChatLog
    ChatLog --> BuildRole
    SystemPrompt --> FullPrompt
    BuildRole --> FullPrompt
    FullPrompt --> ChatCall
```

The assembly process at [SAM/SAM.py:79-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L79-L95):

```python
current_session_chat_cache = session_chat_cache()
chat_log = list(current_session_chat_cache)

# ... build_role_message defined ...

system_prompt = {"role": "system", "content": personality_system_prompt + "\n\n" + chat_history_system_prompt}

full_prompt = [
    system_prompt,
    *[build_role_message(entry) for entry in chat_log]
]
```

**Sources:** [SAM/SAM.py:78-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L78-L95), [SAM/SAM.py:113-133](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L113-L133)

---

## Model Parameters

The LLM behavior is controlled through an `options` dictionary passed to the Ollama `chat()` function.

### Parameter Specifications

```mermaid
graph LR
    subgraph "Standard Conversation Parameters"
        StdTemp["temperature: 0.5"]
        StdCtx["num_ctx: 16384"]
        StdThink["think: True"]
    end
    
    subgraph "File-Based Conversation Parameters"
        FileTemp["temperature: 1"]
        FileCtx["num_ctx: 16384"]
        FileThink["think: True"]
    end
    
    StdTemp -.->|"Lower temperature<br/>for consistency"| Comparison
    FileTemp -.->|"Higher temperature<br/>for creativity"| Comparison
    StdCtx -.->|"Same context window"| Comparison
    FileCtx -.->|"Same context window"| Comparison
```

| Parameter | Standard Conversation | File-Based Conversation | Description |
|-----------|----------------------|-------------------------|-------------|
| `num_ctx` | 16384 | 16384 | Context window size (tokens) |
| `temperature` | 0.5 | 1.0 | Sampling temperature (lower = more deterministic) |
| `think` | `True` | `True` | Enable chain-of-thought reasoning mode |

**Standard Conversation Options** at [SAM/SAM.py:101-105](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L101-L105):

```python
options={
    'num_ctx': 16384,
    'temperature': 0.5,
    'think': True
}
```

**File-Based Conversation Options** at [SAM/SAM.py:139-143](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L139-L143):

```python
options={
    'num_ctx': 16384,
    'temperature': 1,
    'think': True
}
```

### Temperature Configuration Rationale

The temperature difference reflects different use cases:

- **Standard Conversation (0.5):** Lower temperature produces more consistent, focused responses for general conversation
- **File-Based Conversation (1.0):** Higher temperature encourages more creative interpretation when working with provided file context

### Context Window

Both modes use `num_ctx: 16384`, providing a 16,384-token context window. This accommodates:

- System prompt content
- Up to 40 messages from the chat cache (see [[In-Memory Channel Cache]])
- Additional file context in file-based mode

### Reasoning Mode

The `think: True` parameter enables the model's chain-of-thought reasoning capability, allowing it to show internal reasoning steps before producing final responses. This is a feature specific to models like `deepseek-r1-abliterated`.

**Sources:** [SAM/SAM.py:101-105](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L101-L105), [SAM/SAM.py:139-143](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L139-L143)

---

## Chat Function Invocation

Both conversation modes use async execution to prevent blocking the Discord bot's event loop.

```mermaid
graph TB
    AsyncWrapper["asyncio.to_thread()"]
    ChatFunc["ollama.chat()"]
    
    ModelParam["model=sam_model_name"]
    MessagesParam["messages=full_prompt"]
    OptionsParam["options={...}"]
    StreamParam["stream=False"]
    
    Response["response.message<br/>(LLM output)"]
    
    AsyncWrapper --> ChatFunc
    ModelParam --> ChatFunc
    MessagesParam --> ChatFunc
    OptionsParam --> ChatFunc
    StreamParam --> ChatFunc
    ChatFunc --> Response
```

The invocation pattern at [SAM/SAM.py:97-107](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L97-L107):

```python
response = await asyncio.to_thread(
    chat,
    model=sam_model_name,
    messages=full_prompt,
    options={
        'num_ctx': 16384,
        'temperature': 0.5,
        'think': True
    },
    stream=False
)
```

### Return Values

Both `sam_converse()` and `sam_converse_files()` return a tuple:

```python
return response.message, system_prompt
```

- `response.message`: The LLM's generated response object
- `system_prompt`: The constructed system prompt dictionary (for logging purposes)

**Sources:** [SAM/SAM.py:97-110](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L97-L110), [SAM/SAM.py:135-148](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L135-L148)

---

## Configuration Summary

### Code Entity Mapping

| Concept | Code Entity | Location |
|---------|-------------|----------|
| Personality definition | `personality_system_prompt` | Imported from `llm_module.system_prompts` |
| Chat history instructions | `chat_history_system_prompt` | Imported from `llm_module.system_prompts` |
| Custom model name | `sam_model_name` | [SAM/SAM.py:22](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L22) |
| Base Ollama model | `sam_ollama_model` | [SAM/SAM.py:23](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L23) |
| Standard conversation handler | `sam_converse()` | [SAM/SAM.py:78-110](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L78-L110) |
| File-based conversation handler | `sam_converse_files()` | [SAM/SAM.py:113-148](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L113-L148) |
| Model creation | `sam_create()` | [SAM/SAM.py:27-48](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L27-L48) |
| Context window size | `num_ctx` option | [SAM/SAM.py:102,140](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py:102,140) |
| Sampling randomness | `temperature` option | [SAM/SAM.py:103,141](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py:103,141) |
| Reasoning mode | `think` option | [SAM/SAM.py:104,142](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py:104,142) |

**Sources:** [SAM/SAM.py:9](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L9), [SAM/SAM.py:22-24](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L22-L24), [SAM/SAM.py:27-148](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/SAM.py#L27-L148)

---

---

This document explains how SAM assembles the complete prompt sent to the LLM. The `build_system_prompt` function combines system prompts, message history, the current user message, and attachment data into a structured array of messages conforming to the Ollama chat API format.

For configuration of system prompts and personality rules, see [[Historical Message Collection & Processing]]. For how the assembled prompt is sent to Ollama and response generation, see [[LLM Generation & Prompt Construction]].

**Sources:** [SAM/llm_module/llm_generate.py:1-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L1-L95)

---

## Prompt Structure Overview

SAM constructs prompts as an array of message objects, each containing a `role` field (`"system"`, `"user"`, or `"assistant"`) and a `content` field with the message text. The final prompt structure follows this format:

| Position | Role | Content | Source |
|----------|------|---------|--------|
| 0 | `"system"` | Combined personality and chat history instructions | `personality_system_prompt` + `chat_history_system_prompt` |
| 1..N | `"user"` / `"assistant"` | Historical messages | `message_cache` from Memory Module |
| N+1 | `"user"` | Current message with prefix and attachments | Formatted current user input |

The `build_system_prompt` function at [SAM/llm_module/llm_generate.py:28-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L28-L52) is responsible for assembling this structure.

**Sources:** [SAM/llm_module/llm_generate.py:28-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L28-L52)

---

## Prompt Assembly Data Flow

**Diagram: End-to-End Prompt Construction Pipeline**

```mermaid
flowchart TD
    Entry["llm_generate_response<br/>(Entry Point)"]
    Entry --> GetCache["get_channel_message_cache<br/>Retrieve message history"]
    Entry --> SortAtt["sort_attachments<br/>Process attachments"]
    
    SortAtt --> DigestAtt["digest_attachments"]
    DigestAtt --> TextData["text_data_string<br/>(Concatenated text)"]
    DigestAtt --> ImageData["image_data<br/>(File paths)"]
    
    GetCache --> MsgCache["message_cache<br/>(deque of messages)"]
    
    MsgCache --> BuildPrompt["build_system_prompt"]
    TextData --> BuildPrompt
    
    BuildPrompt --> SysPrompt["Construct system_prompt<br/>dict"]
    BuildPrompt --> ProcUser["process_message<br/>Format current message"]
    BuildPrompt --> FormatUser["Add prefix marker"]
    BuildPrompt --> AppendText["Append text_data if present"]
    BuildPrompt --> AssembleFull["Assemble full_prompt array"]
    
    SysPrompt --> SysContent["personality_system_prompt +<br/>chat_history_system_prompt"]
    
    AssembleFull --> FullPromptArr["full_prompt =<br/>[system_prompt,<br/>*message_cache,<br/>user_prompt]"]
    
    FullPromptArr --> Return["Return:<br/>full_prompt,<br/>system_prompt,<br/>message_cache,<br/>cached_user_message"]
    
    Return --> GenChat["llm_generate_chat_response"]
    GenChat --> OllamaAPI["Ollama chat API"]
```

**Sources:** [SAM/llm_module/llm_generate.py:16-70](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L16-L70)

---

## System Prompt Construction

The system prompt is the first message in the prompt array and contains immutable instructions that define SAM's identity and conversation handling rules. It is constructed by concatenating two components:

```python
system_prompt = {
    "role": "system", "content":
        personality_system_prompt + "\n" + chat_history_system_prompt
}
```

- **`personality_system_prompt`**: Defines SAM's identity, tone constraints, and output format requirements (documented in [[Historical Message Collection & Processing]])
- **`chat_history_system_prompt`**: Provides rules for handling message history and context (documented in [[Historical Message Collection & Processing]])

These prompts are imported from `llm_module.system_prompts` at [SAM/llm_module/llm_generate.py:8](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L8) and remain constant across all requests. The concatenation occurs at [SAM/llm_module/llm_generate.py:29-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L29-L32).

**Sources:** [SAM/llm_module/llm_generate.py:8](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L8), [SAM/llm_module/llm_generate.py:29-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L29-L32)

---

## User Message Processing and Formatting

The current user message undergoes several transformations before inclusion in the prompt:

**Diagram: User Message Transformation Pipeline**

```mermaid
flowchart LR
    DiscordMsg["Discord message object"]
    DiscordMsg --> ProcMsg["process_message(bot, message)"]
    
    ProcMsg --> UserContent["user_content dict<br/>{role: 'user',<br/>content: '...'}"]
    
    UserContent --> DeepCopy1["copy.deepcopy<br/>(user_prompt)"]
    UserContent --> DeepCopy2["copy.deepcopy<br/>(cached_user_message)"]
    
    DeepCopy1 --> AddPrefix["Add prefix:<br/>'(NEW MESSAGE TO RESPOND TO)\\n'"]
    
    AddPrefix --> UserPrompt["user_prompt<br/>(for LLM)"]
    
    DeepCopy2 --> CachedMsg["cached_user_message<br/>(for memory cache)"]
    
    UserPrompt --> CheckText{text_data exists?}
    CachedMsg --> CheckText
    
    CheckText -->|Yes| AppendText["Append text_data<br/>to content field"]
    CheckText -->|No| Final["Final messages"]
    
    AppendText --> Final
```

### Processing Steps

1. **Message Processing**: The raw Discord message is converted to a standardized format via `process_message` at [SAM/llm_module/llm_generate.py:34](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L34). This function (from `memory_module.process_message`) formats the message with the appropriate `role` field and extracts content.

2. **Deep Copy Creation**: Two copies of the processed message are created at [SAM/llm_module/llm_generate.py:36](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L36) and [SAM/llm_module/llm_generate.py:40](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L40):
   - `user_prompt`: The version sent to the LLM
   - `cached_user_message`: The version stored in memory (without the prefix marker)

3. **Prefix Addition**: The `user_prompt` content is prefixed with `"(NEW MESSAGE TO RESPOND TO)\n"` at [SAM/llm_module/llm_generate.py:37-38](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L37-L38). This marker signals to the LLM which message requires a response, distinguishing it from historical messages.

4. **Text Attachment Integration**: If `text_data` exists (from file attachments), it is appended to both `user_prompt` and `cached_user_message` content at [SAM/llm_module/llm_generate.py:42-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L42-L44).

**Sources:** [SAM/llm_module/llm_generate.py:34-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L34-L44)

---

## Attachment Processing

Before prompt construction, attachments are processed via the `sort_attachments` function at [SAM/llm_module/llm_generate.py:16-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L16-L25):

```python
async def sort_attachments(attachments):
    text_data = None
    text_data_string = None
    image_data = None
    if attachments:
        text_data, image_data = await digest_attachments(attachments)
    if text_data is not None:
        text_data_string = "".join(text_data)

    return text_data_string, image_data
```

### Attachment Handling Flow

| Attachment Type | Processing | Integration |
|----------------|------------|-------------|
| Text files (`.txt`, `.md`, `.json`, etc.) | Content extracted via `digest_attachments`, concatenated into `text_data_string` | Appended to user message content |
| Images | File paths extracted via `digest_attachments` into `image_data` | Currently unused (vision model integration is TODO) |

The `digest_attachments` function is imported from `discord_module.discord_functions.utility.download_discord_attachments` at [SAM/llm_module/llm_generate.py:4](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L4).

**Note**: Image processing is currently disabled. The code comment at [SAM/llm_module/llm_generate.py:61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L61) states: `"todo -- re-add vision model for image attachments, right now we are just dropping it after getting the file path"`.

**Sources:** [SAM/llm_module/llm_generate.py:4](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L4), [SAM/llm_module/llm_generate.py:16-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L16-L25), [SAM/llm_module/llm_generate.py:61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L61)

---

## Full Prompt Assembly

The final prompt array is assembled at [SAM/llm_module/llm_generate.py:46-50](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L46-L50):

```python
full_prompt = [
    system_prompt,
    *message_cache,
    user_prompt
]
```

**Diagram: Full Prompt Structure**

```mermaid
graph TD
    FullPrompt["full_prompt<br/>(Array of message dicts)"]
    
    FullPrompt --> Idx0["[0] system_prompt"]
    FullPrompt --> Idx1N["[1..N] *message_cache<br/>(Historical messages)"]
    FullPrompt --> IdxN1["[N+1] user_prompt<br/>(Current message)"]
    
    Idx0 --> Sys["role: 'system'<br/>content: personality_system_prompt +<br/>chat_history_system_prompt"]
    
    Idx1N --> Hist["role: 'user' | 'assistant'<br/>content: Previous messages<br/>(up to 40 from cache)"]
    
    IdxN1 --> User["role: 'user'<br/>content: '(NEW MESSAGE TO RESPOND TO)\\n' +<br/>message_content +<br/>text_data (if present)"]
```

### Array Construction Details

- **Position 0**: System prompt with combined personality and chat history instructions
- **Positions 1..N**: Historical messages from `message_cache` (unpacked via `*` operator). The cache contains up to 40 messages (see [[In-Memory Channel Cache]])
- **Position N+1**: The formatted current user message with prefix marker and attachments

The spread operator (`*message_cache`) at [SAM/llm_module/llm_generate.py:48](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L48) unpacks the cached messages deque into individual array elements.

**Sources:** [SAM/llm_module/llm_generate.py:46-50](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L46-L50)

---

## Return Values and Usage

The `build_system_prompt` function returns four values at [SAM/llm_module/llm_generate.py:52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L52):

```python
return full_prompt, system_prompt, message_cache, cached_user_message
```

| Return Value | Type | Purpose | Used By |
|--------------|------|---------|---------|
| `full_prompt` | Array of message dicts | Complete prompt sent to Ollama | `llm_generate_chat_response` at [SAM/llm_module/llm_generate.py:73-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L73-L94) |
| `system_prompt` | Dict | System message for logging | Included in response dict at [SAM/llm_module/llm_generate.py:92](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L92) |
| `message_cache` | Deque of message dicts | Historical context for logging | Included in response dict at [SAM/llm_module/llm_generate.py:93](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L93) |
| `cached_user_message` | Dict | User message without prefix for memory | Stored in memory cache and included in response dict at [SAM/llm_module/llm_generate.py:67](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L67) |

### Integration with Response Generation

The `llm_generate_response` entry point at [SAM/llm_module/llm_generate.py:56-70](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L56-L70) orchestrates the complete flow:

1. Retrieves message cache via `get_channel_message_cache` at [SAM/llm_module/llm_generate.py:57](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L57)
2. Processes attachments via `sort_attachments` at [SAM/llm_module/llm_generate.py:59](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L59)
3. Builds the prompt via `build_system_prompt` at [SAM/llm_module/llm_generate.py:63](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L63)
4. Generates the response via `llm_generate_chat_response` at [SAM/llm_module/llm_generate.py:65](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L65)
5. Augments the response dict with `user` (cached_user_message) and `file_txt` (text_data) at [SAM/llm_module/llm_generate.py:67-68](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L67-L68)

The complete response structure includes all components needed for post-processing, logging, and memory updates (see [[LLM Generation & Prompt Construction]]).

**Sources:** [SAM/llm_module/llm_generate.py:52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L52), [SAM/llm_module/llm_generate.py:56-70](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L56-L70), [SAM/llm_module/llm_generate.py:73-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L73-L94)

---

## Configuration Dependencies

Prompt construction relies on the following imported modules and configuration:

| Import | Source File | Purpose |
|--------|-------------|---------|
| `LLM_CONFIG.SAM` | `llm_module.llm_create` | Model configuration (used by `llm_generate_chat_response`) |
| `personality_system_prompt` | `llm_module.system_prompts` | SAM's identity and constraints |
| `chat_history_system_prompt` | `llm_module.system_prompts` | History handling instructions |
| `get_channel_message_cache` | `memory_module.message_history` | Retrieves cached historical messages |
| `process_message` | `memory_module.process_message` | Formats Discord messages |
| `digest_attachments` | `discord_module.discord_functions.utility.download_discord_attachments` | Extracts attachment content |
| `split_response` | `utility_scripts.utility` | Post-processes LLM output |

These imports are declared at [SAM/llm_module/llm_generate.py:1-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L1-L13).

**Sources:** [SAM/llm_module/llm_generate.py:1-13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L1-L13)

---

---

This document covers the actual execution of LLM inference through the Ollama API, including the main response generation entry point, API interaction mechanics, async thread handling, and response post-processing. This is the final stage of the LLM integration subsystem where prompts are sent to the language model and raw responses are returned.

For information about how prompts are constructed prior to generation, see [[LLM Generation & Prompt Construction]]. For details on the underlying configuration and model selection, see [[In-Memory Channel Cache]].

## Response Generation Flow

The response generation subsystem orchestrates the complete process from receiving a message with attachments to returning a structured response dictionary. The flow begins with attachment preprocessing, proceeds through prompt assembly, executes the Ollama API call, and concludes with response cleaning and packaging.

### High-Level Process Flow

```mermaid
flowchart TD
    Entry["llm_generate_response()"] --> GetCache["get_channel_message_cache()"]
    GetCache --> SortAtt["sort_attachments()"]
    
    SortAtt --> DigestAtt["digest_attachments()"]
    DigestAtt --> TextData["text_data_string"]
    DigestAtt --> ImageData["image_data"]
    
    Entry --> BuildPrompt["build_system_prompt()"]
    BuildPrompt --> FullPrompt["full_prompt list"]
    BuildPrompt --> SysPrompt["system_prompt dict"]
    BuildPrompt --> Cache["message_cache"]
    BuildPrompt --> UserMsg["cached_user_message"]
    
    FullPrompt --> GenChat["llm_generate_chat_response()"]
    GenChat --> AsyncThread["asyncio.to_thread()"]
    AsyncThread --> OllamaCall["chat() - Ollama API"]
    
    OllamaCall --> Response["ChatResponse object"]
    Response --> Clean["Replace apostrophes"]
    Clean --> Split["split_response()"]
    
    Split --> ReturnDict["Return response dict"]
    ReturnDict --> Content["'content': split messages"]
    ReturnDict --> Message["'message': ChatResponse.message"]
    ReturnDict --> Prompt["'prompt': system_prompt"]
    ReturnDict --> History["'history': message_cache"]
    ReturnDict --> User["'user': cached_user_message"]
    ReturnDict --> FileTxt["'file_txt': text_data"]
    
    style Entry fill:#f9f9f9
    style GenChat fill:#f9f9f9
    style OllamaCall fill:#f9f9f9
```

**Sources:** [SAM/llm_module/llm_generate.py:1-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L1-L95)

## Main Entry Point: llm_generate_response

The `llm_generate_response` function at [SAM/llm_module/llm_generate.py:56-70](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L56-L70) serves as the primary interface for generating LLM responses. It coordinates attachment processing, message cache retrieval, prompt construction, and response generation.

### Function Signature and Process

| Step | Function/Operation | Purpose |
|------|-------------------|---------|
| 1 | `get_channel_message_cache(bot, message)` | Retrieve cached conversation history |
| 2 | `sort_attachments(attachments)` | Process and categorize attachments |
| 3 | `build_system_prompt(...)` | Assemble complete prompt structure |
| 4 | `llm_generate_chat_response(...)` | Execute Ollama API call |
| 5 | Response enrichment | Add user message and file text to response |

### Response Enrichment

After receiving the base response from `llm_generate_chat_response`, the function enriches it with additional context:

```python
response["user"] = cached_user_message
response["file_txt"] = text_data
```

This enrichment at [SAM/llm_module/llm_generate.py:67-68](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L67-L68) ensures downstream components (logging, caching) have access to the complete interaction context.

**Sources:** [SAM/llm_module/llm_generate.py:56-70](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L56-L70)

## Attachment Processing Integration

The `sort_attachments` function at [SAM/llm_module/llm_generate.py:16-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L16-L25) provides a simplified interface to the attachment digestion system. It delegates to `digest_attachments` and separates text and image data.

### Attachment Categorization

```mermaid
flowchart LR
    Input["attachments parameter"] --> Check{"attachments exist?"}
    Check -->|Yes| Digest["digest_attachments()"]
    Check -->|No| NullOut["text_data = None<br/>image_data = None"]
    
    Digest --> TextList["text_data: list"]
    Digest --> ImageList["image_data: list"]
    
    TextList --> Join["Join to text_data_string"]
    Join --> Return["Return (text_data_string, image_data)"]
    ImageList --> Return
    NullOut --> Return
```

### Vision Model Note

The code includes a TODO comment at [SAM/llm_module/llm_generate.py:61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L61) indicating that vision model integration is currently disabled:

```python
#  todo -- re-add vision model for image attachments, right now we are just dropping it after getting the file path
```

Currently, `image_data` is extracted but not utilized in prompt construction. Only `text_data` is incorporated into the user message.

**Sources:** [SAM/llm_module/llm_generate.py:16-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L16-L25), [SAM/llm_module/llm_generate.py:59-61](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L59-L61)

## Ollama API Integration

The `llm_generate_chat_response` function at [SAM/llm_module/llm_generate.py:73-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L73-L94) handles the actual communication with the Ollama service. It wraps synchronous Ollama calls in async execution and applies configuration settings.

### API Call Structure

```mermaid
graph TB
    subgraph "llm_generate_chat_response"
        Entry["Function entry with:<br/>- full_prompt<br/>- system_prompt<br/>- message_cache"]
        
        AsyncWrap["asyncio.to_thread()"]
        Entry --> AsyncWrap
        
        AsyncWrap --> ChatCall["chat() function"]
        
        subgraph "Ollama chat() parameters"
            Model["model: CONFIG.MODEL_NAME"]
            Messages["messages: full_prompt"]
            Options["options: dict"]
            Stream["stream: False"]
        end
        
        ChatCall --> Model
        ChatCall --> Messages
        ChatCall --> Options
        ChatCall --> Stream
        
        subgraph "options dict"
            NumCtx["num_ctx: CONFIG.DEFAULT_CONTEXT"]
            Temp["temperature: CONFIG.DEFAULT_TEMPERATURE"]
            Think["think: True"]
        end
        
        Options --> NumCtx
        Options --> Temp
        Options --> Think
        
        ChatCall --> Response["ChatResponse object"]
        Response --> Extract["response.message.content"]
        Extract --> Clean["Replace ' with \\'"]
        Clean --> Split["split_response(cleaned)"]
        
        Split --> Dict["Return dict with:<br/>- content<br/>- message<br/>- prompt<br/>- history"]
    end
```

### Configuration Application

The function applies configuration from `LLM_CONFIG.SAM` at [SAM/llm_module/llm_generate.py:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L13):

| Configuration Key | Purpose | Source |
|------------------|---------|--------|
| `MODEL_NAME` | Identifies the Ollama model to use | `CONFIG.MODEL_NAME` |
| `DEFAULT_CONTEXT` | Sets context window size (tokens) | `CONFIG.DEFAULT_CONTEXT` |
| `DEFAULT_TEMPERATURE` | Controls response randomness | `CONFIG.DEFAULT_TEMPERATURE` |

The `think: True` option at [SAM/llm_module/llm_generate.py:82](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L82) enables the model's internal reasoning process, which is later captured in the response for logging purposes.

**Sources:** [SAM/llm_module/llm_generate.py:73-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L73-L94), [SAM/llm_module/llm_generate.py:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L13)

## Async Execution Model

The response generation uses `asyncio.to_thread` at [SAM/llm_module/llm_generate.py:75-85](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L75-L85) to execute the synchronous Ollama `chat` function in a thread pool, preventing blocking of the async event loop.

### Thread Execution Pattern

```mermaid
sequenceDiagram
    participant Pipeline as LLM Pipeline
    participant GenFunc as llm_generate_chat_response
    participant AsyncIO as asyncio.to_thread
    participant ThreadPool as Thread Pool
    participant Ollama as Ollama API

    Pipeline->>GenFunc: await llm_generate_chat_response()
    GenFunc->>AsyncIO: await asyncio.to_thread(chat, ...)
    AsyncIO->>ThreadPool: Submit synchronous task
    ThreadPool->>Ollama: chat(model, messages, options)
    Note over Ollama: Synchronous inference execution
    Ollama-->>ThreadPool: ChatResponse
    ThreadPool-->>AsyncIO: ChatResponse
    AsyncIO-->>GenFunc: ChatResponse
    GenFunc->>GenFunc: Clean and package response
    GenFunc-->>Pipeline: response dict
```

This pattern allows the Discord bot to remain responsive to other events while waiting for potentially long-running LLM inference operations.

**Sources:** [SAM/llm_module/llm_generate.py:75-85](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L75-L85)

## Response Structure

The `llm_generate_chat_response` function returns a dictionary with standardized keys that downstream components depend on.

### Response Dictionary Schema

| Key | Type | Description | Line Reference |
|-----|------|-------------|----------------|
| `content` | `list[str]` | Response text split for Discord length limits | [SAM/llm_module/llm_generate.py:90](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L90) |
| `message` | `Message` | Full Ollama ChatResponse.message object | [SAM/llm_module/llm_generate.py:91](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L91) |
| `prompt` | `dict` | System prompt with role and content | [SAM/llm_module/llm_generate.py:92](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L92) |
| `history` | `list[dict]` | Message cache used for context | [SAM/llm_module/llm_generate.py:93](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L93) |
| `user` | `dict` | Cached user message (added by parent) | [SAM/llm_module/llm_generate.py:67](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L67) |
| `file_txt` | `str` or `None` | Concatenated text from attachments (added by parent) | [SAM/llm_module/llm_generate.py:68](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L68) |

### Message Object Structure

The `response.message` object from Ollama contains:

- `content`: The raw text response from the model
- Additional metadata about the generation (tokens, timing, etc.)

The `message` object preserves the complete Ollama response for detailed logging, while `content` provides the cleaned, split text ready for Discord transmission.

**Sources:** [SAM/llm_module/llm_generate.py:89-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L89-L94), [SAM/llm_module/llm_generate.py:67-68](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L67-L68)

## Response Post-Processing

Two post-processing operations occur on the raw model output before packaging the response.

### Apostrophe Escaping

At [SAM/llm_module/llm_generate.py:87](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L87), single quotes are escaped:

```python
cleaned = response.message.content.replace("'", "\\'")
```

This prevents issues with downstream systems that may use single-quoted strings.

### Message Splitting

The `split_response` utility function at [SAM/llm_module/llm_generate.py:90](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L90) segments the response into chunks compatible with Discord's message length limits (typically 2000 characters). This returns a list of strings rather than a single string.

### Post-Processing Flow

```mermaid
flowchart LR
    Raw["response.message.content"] --> Escape["Replace ' with \\'"]
    Escape --> Split["split_response()"]
    Split --> List["List of message chunks"]
    List --> Package["response['content']"]
    
    Raw2["response.message"] --> Direct["response['message']"]
```

The cleaned and split content is stored in the `content` key, while the original `message` object is preserved separately for logging purposes.

**Sources:** [SAM/llm_module/llm_generate.py:87](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L87), [SAM/llm_module/llm_generate.py:90](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L90)

## Integration with Upstream Components

The response generation functions integrate tightly with several upstream systems:

### Data Dependencies

```mermaid
graph TB
    subgraph "Input Dependencies"
        Bot["bot: Discord.Client"]
        Msg["message: discord.Message"]
        Att["attachments: list or None"]
    end
    
    subgraph "Imported Functions"
        GetCache["get_channel_message_cache()<br/>from memory_module"]
        DigestAtt["digest_attachments()<br/>from discord_module"]
        BuildPrompt["build_system_prompt()<br/>local function"]
        ProcessMsg["process_message()<br/>from memory_module"]
        Split["split_response()<br/>from utility_scripts"]
    end
    
    subgraph "Imported Data"
        Config["LLM_CONFIG.SAM<br/>from llm_module.llm_create"]
        PersProm["personality_system_prompt<br/>from llm_module.system_prompts"]
        HistProm["chat_history_system_prompt<br/>from llm_module.system_prompts"]
    end
    
    subgraph "External API"
        OllamaAPI["chat()<br/>from ollama package"]
    end
    
    LLMGenResp["llm_generate_response()"] --> GetCache
    LLMGenResp --> DigestAtt
    LLMGenResp --> BuildPrompt
    
    BuildPrompt --> ProcessMsg
    BuildPrompt --> PersProm
    BuildPrompt --> HistProm
    
    LLMGenChat["llm_generate_chat_response()"] --> Config
    LLMGenChat --> OllamaAPI
    LLMGenChat --> Split
```

**Sources:** [SAM/llm_module/llm_generate.py:1-11](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L1-L11), [SAM/llm_module/llm_generate.py:28-52](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L28-L52), [SAM/llm_module/llm_generate.py:73-94](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L73-L94)

## Error Handling

The current implementation does not include explicit error handling for Ollama API failures. Exceptions from the `chat` call will propagate up through `asyncio.to_thread` to the calling context in the LLM pipeline, where they should be handled by the pipeline's error management logic.

Potential failure points:
- Ollama service unavailability
- Model not found
- Context length exceeded
- Invalid message format
- Network timeouts

**Sources:** [SAM/llm_module/llm_generate.py:75-85](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/llm_module/llm_generate.py#L75-L85)

---
