# Web Console

The Web Console is a browser-based interface for SAM implemented using p5.js and custom JavaScript components. This subsystem is independent of the core Discord bot and LLM pipeline, representing an incomplete secondary user interface.

For the primary Discord-based interaction system, see [[Discord Commands & Slash Commands]]. For general utilities, see [[Utility Scripts & Rate Limiting]].

---

## Overview and Purpose

The Web Console provides a web-based UI for SAM interaction. The implementation consists of [SAM/web_console/web_console/index.html](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/index.html) as the entry point, loading p5.js v1.11.11 from CDN and defining the `TextField` class in [SAM/web_console/web_console/functions/text_input.js](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js).

**Status**: Incomplete implementation. References to `site.js` and `style.css` in [index.html:16-17]() point to non-existent files. No backend integration exists.

**Implemented Components:**
- `index.html`: HTML entry point, CDN script loading
- `TextField` class: Auto-resizing `<textarea>` with keyboard handling
- p5.js integration: DOM manipulation via `createElement()`, `windowWidth`, `windowHeight`

**Missing Components:**
- `site.js`: Main application logic (referenced but not present)
- `style.css`: CSS definitions (referenced but not present)
- Backend HTTP server for SAM integration
- API endpoints to route messages to `llm_chat` pipeline

**Sources:** [SAM/web_console/web_console/index.html](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/index.html), [SAM/web_console/web_console/functions/text_input.js](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js)

---

## Architecture and File Structure

**File Structure Diagram**

```mermaid
graph TB
    Browser["Browser"]
    
    subgraph WebConsoleFiles["SAM/web_console/web_console/"]
        IndexHTML["index.html"]
        SiteJS["site.js<br/>(missing)"]
        StyleCSS["style.css<br/>(missing)"]
        TextInputJS["functions/text_input.js"]
    end
    
    subgraph ExternalCDN["CDN: jsdelivr.net"]
        P5CoreCDN["p5@1.11.11/lib/p5.js"]
        P5SoundCDN["p5@1.11.11/lib/addons/p5.sound.min.js"]
    end
    
    subgraph TextFieldClass["TextField class"]
        Constructor["constructor()"]
        InputElement["this.input<br/>(createElement('textarea'))"]
        DisplayMethod["display()"]
        AutoResizeMethod["autoResize()"]
        SubmitTextMethod["submitText()"]
    end
    
    Browser -->|"GET"| IndexHTML
    IndexHTML -->|"<script src>"| P5CoreCDN
    IndexHTML -->|"<script src>"| P5SoundCDN
    IndexHTML -->|"<script src>"| SiteJS
    IndexHTML -->|"<script src>"| TextInputJS
    IndexHTML -->|"<link href>"| StyleCSS
    
    TextInputJS -->|"defines"| TextFieldClass
    Constructor -->|"creates"| InputElement
    InputElement -->|"event: input"| AutoResizeMethod
    InputElement -->|"event: keydown"| SubmitTextMethod
```

**Sources:** [SAM/web_console/web_console/index.html:1-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/index.html#L1-L19), [SAM/web_console/web_console/functions/text_input.js:1-45](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L1-L45)

---

## HTML Entry Point

The `index.html` file serves as the entry point for the Web Console. It loads required libraries and scripts in a specific order to ensure proper initialization.

### Document Structure

| Element | Purpose | Location |
|---------|---------|----------|
| p5.js core library | Provides graphics and DOM manipulation capabilities | CDN v1.11.11 |
| p5.sound addon | Audio functionality (loaded but usage unclear) | CDN v1.11.11 |
| style.css | Visual styling (file not present) | Local reference |
| site.js | Main application logic (file not present) | Local reference |
| text_input.js | TextField component implementation | Local file |

### Script Loading Sequence

**Resource Loading Flow**

```mermaid
sequenceDiagram
    participant Browser
    participant IndexHTML as "index.html"
    participant CDN as "jsdelivr.net"
    participant LocalFS as "Local Filesystem"
    
    Browser->>IndexHTML: "GET /"
    IndexHTML->>CDN: "GET p5@1.11.11/lib/p5.js"
    CDN-->>IndexHTML: "p5.js (provides createElement, windowWidth, etc.)"
    IndexHTML->>CDN: "GET p5@1.11.11/lib/addons/p5.sound.min.js"
    CDN-->>IndexHTML: "p5.sound.min.js"
    IndexHTML->>LocalFS: "GET style.css"
    LocalFS-->>IndexHTML: "404 (file missing)"
    IndexHTML->>LocalFS: "EXECUTE site.js"
    LocalFS-->>IndexHTML: "404 (file missing)"
    IndexHTML->>LocalFS: "EXECUTE functions/text_input.js"
    LocalFS-->>IndexHTML: "TextField class defined"
    IndexHTML-->>Browser: "Page ready (incomplete)"
```

The `<main>` element at [SAM/web_console/web_console/index.html:14-15](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/index.html#L14-L15) is empty, indicating p5.js scripts are expected to create DOM elements dynamically via `createElement()`.

**Sources:** [SAM/web_console/web_console/index.html:1-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/index.html#L1-L19)

---

## TextField Component

The `TextField` class in [SAM/web_console/web_console/functions/text_input.js:1-45](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L1-L45) implements an auto-resizing `<textarea>` element using p5.js DOM manipulation.

### Class Structure and Code Entities

**TextField Class Structure**

```mermaid
classDiagram
    class TextField {
        -input : p5Element
        +constructor()
        +display()
        +autoResize()
        +submitText()
    }
    
    class p5Element {
        <<external: p5.js>>
        +position(x, y)
        +size(w, h)
        +style(property, value)
        +attribute(attr, value)
        +input(callback)
        +show()
        +value()
        +elt : HTMLTextAreaElement
    }
    
    class HTMLTextAreaElement {
        <<DOM>>
        +style.height : string
        +scrollHeight : number
        +addEventListener(event, handler)
    }
    
    TextField --> p5Element : "this.input = createElement('textarea')"
    p5Element --> HTMLTextAreaElement : "this.input.elt"
```

**Constructor Parameters and Positioning:**

| Property | Value | Line Reference |
|----------|-------|----------------|
| Position X | `windowWidth * 0.25` | [text_input.js:4](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L4) |
| Position Y | `windowHeight * 0.75` | [text_input.js:4](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L4) |
| Initial Width | `windowWidth * 0.5` | [text_input.js:5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L5) |
| Initial Height | `20` pixels | [text_input.js:5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L5) |

### Initialization and Configuration

The `constructor()` at [SAM/web_console/web_console/functions/text_input.js:2-27](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L2-L27) executes the following operations:

**Initialization Sequence:**

| Step | Code Entity | Operation | Line |
|------|-------------|-----------|------|
| 1 | `createElement('textarea')` | Creates `<textarea>` DOM element | [text_input.js:3](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L3) |
| 2 | `this.input.position()` | Sets position to `(windowWidth * 0.25, windowHeight * 0.75)` | [text_input.js:4](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L4) |
| 3 | `this.input.size()` | Sets dimensions to `(windowWidth * 0.5, 20)` | [text_input.js:5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L5) |
| 4 | `this.input.style()` | Applies CSS properties (8 calls) | [text_input.js:8-14](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L8-L14) |
| 5 | `this.input.attribute()` | Sets `wrap="soft"` | [text_input.js:15](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L15) |
| 6 | `this.input.input()` | Binds `autoResize()` to input event | [text_input.js:18](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L18) |
| 7 | `this.input.elt.addEventListener()` | Binds keydown handler for Enter/Shift+Enter | [text_input.js:21-26](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L21-L26) |

**Applied CSS Styles:**

| Property | Value | Line Reference |
|----------|-------|----------------|
| `font-size` | `'16px'` | [text_input.js:8](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L8) |
| `background-color` | `'#333333'` | [text_input.js:9](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L9) |
| `color` | `'#ffffff'` | [text_input.js:10](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L10) |
| `border-radius` | `'10px'` | [text_input.js:11](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L11) |
| `border` | `'2px solid #333333'` | [text_input.js:12](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L12) |
| `padding` | `'10px'` | [text_input.js:13](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L13) |
| `resize` | `'none'` | [text_input.js:14](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/text_input.js#L14) |

**Sources:** [SAM/web_console/web_console/functions/text_input.js:2-27](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L2-L27)

---

## Auto-Resize Functionality

The `autoResize()` method at [SAM/web_console/web_console/functions/text_input.js:34-38](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L34-L38) implements dynamic height adjustment for the `<textarea>` element.

### Resize Algorithm

**Auto-Resize Flow**

```mermaid
flowchart TD
    UserInput["User types in textarea"]
    InputEvent["'input' event fires"]
    CallAutoResize["this.autoResize() invoked"]
    ResetHeight["this.input.elt.style.height = '20px'"]
    GetScrollHeight["Read this.input.elt.scrollHeight"]
    CalcHeight["newHeight = scrollHeight - 20"]
    SetHeight["this.input.elt.style.height = newHeight + 'px'"]
    
    UserInput --> InputEvent
    InputEvent --> CallAutoResize
    CallAutoResize --> ResetHeight
    ResetHeight --> GetScrollHeight
    GetScrollHeight --> CalcHeight
    CalcHeight --> SetHeight
    SetHeight -.->|"Continues typing"| UserInput
```

**Algorithm Implementation:**

| Step | Code | Purpose |
|------|------|---------|
| 1 | `const padding = 20;` | Defines total vertical padding (10px top + 10px bottom) |
| 2 | `this.input.elt.style.height = '20px';` | Resets to minimum height (allows shrinking) |
| 3 | `this.input.elt.scrollHeight` | Reads actual content height including padding |
| 4 | `this.input.elt.style.height = (scrollHeight - padding) + 'px';` | Sets height to content size minus padding |

**Event Binding:** Registered at [SAM/web_console/web_console/functions/text_input.js:18](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L18) via `this.input.input(() => this.autoResize())`. The p5.js `input()` method wraps the native `addEventListener('input', ...)`.

**Sources:** [SAM/web_console/web_console/functions/text_input.js:18](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L18), [SAM/web_console/web_console/functions/text_input.js:34-38](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L34-L38)

---

## Keyboard Interaction and Text Submission

The `TextField` class implements custom keyboard event handling at [SAM/web_console/web_console/functions/text_input.js:21-26](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L21-L26) to differentiate between line breaks (Shift+Enter) and submission (Enter).

### Keyboard Event Handling

**Keydown Event Flow**

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> KeydownEvent : "keydown event"
    
    KeydownEvent --> CheckKey : "event handler"
    CheckKey --> CheckEnterKey : "e.key === 'Enter'?"
    
    CheckEnterKey --> CheckShiftKey : "true"
    CheckEnterKey --> Idle : "false (other key)"
    
    CheckShiftKey --> AllowNewline : "e.shiftKey === true"
    CheckShiftKey --> PreventDefault : "e.shiftKey === false"
    
    AllowNewline --> Idle : "default behavior"
    PreventDefault --> CallSubmitText : "e.preventDefault()"
    CallSubmitText --> ConsoleLog : "console.log(this.input.value())"
    ConsoleLog --> ClearField : "this.input.value('')"
    ClearField --> ResetHeight : "this.autoResize()"
    ResetHeight --> Idle
```

**Event Listener Code Structure:**

```
this.input.elt.addEventListener('keydown', (e) => {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault();
    this.submitText();
  }
});
```

The listener is attached directly to `this.input.elt` (the native HTMLTextAreaElement) rather than the p5.js wrapper, enabling access to the raw KeyboardEvent object.

### Submit Process

The `submitText()` method at [SAM/web_console/web_console/functions/text_input.js:40-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L40-L44) executes three operations:

| Operation | Code | Purpose |
|-----------|------|---------|
| Log to console | `console.log(this.input.value())` | Outputs text content to browser console |
| Clear textarea | `this.input.value('')` | Resets input field to empty string |
| Reset dimensions | `this.autoResize()` | Returns textarea to minimal 20px height |

**Current Limitation:** No backend communication exists. The text is only logged to `console.log()`. Integration with SAM's `llm_chat` pipeline (see [[Core Architecture & Message Pipeline]]) would require:
- HTTP POST to a backend endpoint
- Message routing to `route_message` (see [[Message Routing & Filtering]])
- Response handling and display

**Sources:** [SAM/web_console/web_console/functions/text_input.js:21-26](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L21-L26), [SAM/web_console/web_console/functions/text_input.js:40-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L40-L44)

---

## Display and Rendering

The `display()` method at [SAM/web_console/web_console/functions/text_input.js:30-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L30-L32) invokes `this.input.show()` to make the textarea visible in the DOM.

### p5.js Integration Pattern

**Expected Integration in site.js (missing):**

The `TextField` class is designed for integration with p5.js's global `setup()` and `draw()` functions:

```javascript
// Expected implementation in site.js (file does not exist)
let textField;

function setup() {
  createCanvas(windowWidth, windowHeight);
  textField = new TextField();
}

function draw() {
  background(0);
  textField.display();
}
```

**p5.js Lifecycle Functions:**

| Function | Invocation | Purpose |
|----------|------------|---------|
| `setup()` | Once on page load | Initialize canvas and create `TextField` instance |
| `draw()` | Continuously (~60fps) | Render background and call `textField.display()` |

The p5.js library automatically provides global variables (`windowWidth`, `windowHeight`) and functions (`createCanvas`, `createElement`, `background`) when loaded from CDN at [SAM/web_console/web_console/index.html:4](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/index.html#L4).

**Sources:** [SAM/web_console/web_console/functions/text_input.js:30-32](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L30-L32), [SAM/web_console/web_console/index.html:4](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/index.html#L4)

---

## Integration with SAM Backend

The Web Console is a frontend-only implementation with no connection to SAM's backend systems. The `submitText()` method only calls `console.log()` with no network communication.

### Current vs. Required Architecture

**Current Implementation (Isolated Frontend)**

```mermaid
graph LR
    Browser["Browser"]
    IndexHTML["index.html"]
    TextField["TextField instance"]
    SubmitText["submitText()"]
    ConsoleLog["console.log()"]
    
    Browser --> IndexHTML
    IndexHTML --> TextField
    TextField --> SubmitText
    SubmitText --> ConsoleLog
```

**Required Architecture for SAM Integration**

```mermaid
graph TB
    subgraph Frontend["Frontend (Browser)"]
        TextFieldClass["TextField"]
        SiteJS["site.js<br/>(missing)"]
        FetchAPI["fetch() API"]
    end
    
    subgraph Backend["Backend (Unimplemented)"]
        HTTPServer["HTTP Server<br/>(Flask/FastAPI)"]
        Endpoint["/api/chat endpoint"]
        RouteMessage["route_message()"]
        LLMChat["llm_chat()"]
        MemoryCache["get_channel_message_cache()"]
        LLMGenerate["llm_generate_response()"]
    end
    
    subgraph External["External Services"]
        OllamaAPI["Ollama API"]
    end
    
    TextFieldClass -->|"submitText()"| SiteJS
    SiteJS -->|"POST /api/chat"| FetchAPI
    FetchAPI -->|"HTTP"| HTTPServer
    HTTPServer --> Endpoint
    Endpoint --> RouteMessage
    RouteMessage --> LLMChat
    LLMChat --> MemoryCache
    LLMChat --> LLMGenerate
    LLMGenerate -->|"generate()"| OllamaAPI
    OllamaAPI -->|"response"| LLMGenerate
    LLMGenerate --> Endpoint
    Endpoint -->|"JSON response"| FetchAPI
    FetchAPI --> SiteJS
    SiteJS -->|"display response"| TextFieldClass
```

### Missing Components

**Backend Infrastructure (Unimplemented):**

| Component | Purpose | Related System |
|-----------|---------|----------------|
| HTTP Server | Accept web requests (Flask/FastAPI/aiohttp) | N/A |
| API Endpoint | Route `/api/chat` to `llm_chat()` | [[Core Architecture & Message Pipeline]] |
| Session Management | Map web sessions to `channel_id` in `channels_dict` | [[In-Memory Channel Cache]] |
| Authentication | User identification and authorization | N/A |
| WebSocket Server (optional) | Real-time bidirectional communication | N/A |

**Frontend Components (Missing):**

| Component | Purpose | Current Status |
|-----------|---------|----------------|
| `site.js` | Implement p5.js `setup()`/`draw()`, HTTP client logic | Referenced but not present |
| `style.css` | CSS styling beyond inline styles | Referenced but not present |
| Response Display | UI to show LLM responses | Not implemented |

The Web Console currently exists as an isolated demo of the `TextField` component with no integration to SAM's Discord bot, `llm_chat` pipeline, memory system (`channels_dict`), or tool ecosystem.

**Sources:** [SAM/web_console/web_console/index.html:16-17](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/index.html#L16-L17), [SAM/web_console/web_console/functions/text_input.js:40-44](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L40-L44)

---

## File References and Dependencies

### Present Files

| File Path | Purpose | Lines |
|-----------|---------|-------|
| `SAM/web_console/web_console/index.html` | HTML entry point, script/style loading | 19 |
| `SAM/web_console/web_console/functions/text_input.js` | `TextField` class definition | 45 |

### Referenced but Missing Files

| File Path | Referenced At | Expected Purpose |
|-----------|---------------|------------------|
| `SAM/web_console/web_console/style.css` | [index.html:9]() | CSS styling definitions |
| `SAM/web_console/web_console/site.js` | [index.html:16]() | p5.js `setup()`/`draw()` and application logic |

### External Dependencies (CDN)

| Library | Version | CDN URL | Purpose |
|---------|---------|---------|---------|
| p5.js | 1.11.11 | `https://cdn.jsdelivr.net/npm/p5@1.11.11/lib/p5.js` | DOM manipulation (`createElement`, `windowWidth`, `windowHeight`) |
| p5.sound | 1.11.11 | `https://cdn.jsdelivr.net/npm/p5@1.11.11/lib/addons/p5.sound.min.js` | Audio functionality (loaded but unused) |

### Excluded from Version Control

The `.gitignore` file at [.gitignore:36-43](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L36-L43) excludes the following web console files:

```
SAM/web_console/web_console/p5.js
SAM/web_console/web_console/p5.sound.min.js
```

These local copies are excluded because the application loads p5.js from CDN instead of local files.

**Sources:** [SAM/web_console/web_console/index.html:4-5](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/index.html#L4-L5), [SAM/web_console/web_console/index.html:9](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/index.html#L9), [SAM/web_console/web_console/index.html:16-17](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/index.html#L16-L17), [.gitignore:36-43](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/.gitignore#L36-L43)

---

## Summary

The Web Console represents an incomplete secondary interface for SAM. The current implementation provides:

**Implemented:**
- Basic HTML structure with p5.js integration
- Functional `TextField` component with auto-resize capability
- Keyboard handling for Enter/Shift+Enter input submission
- Dark-themed, responsive textarea styling

**Missing:**
- Backend integration with SAM's LLM pipeline
- HTTP server and API endpoints
- Main application logic (`site.js`)
- Visual styling definitions (`style.css`)
- Response display and conversation history
- Authentication and session management

The TextField component is production-ready and demonstrates solid UX patterns (auto-resize, keyboard shortcuts), but the Web Console as a whole requires significant additional development to function as a complete alternative interface to the Discord bot.

**Sources:** [SAM/web_console/web_console/index.html:1-19](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/index.html#L1-L19), [SAM/web_console/web_console/functions/text_input.js:1-45](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/web_console/web_console/functions/text_input.js#L1-L45)

---
