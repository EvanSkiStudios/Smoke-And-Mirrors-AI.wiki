# Vision & Image Processing

## Purpose and Scope

This document covers the system's handling of file attachments sent to the Discord bot. It details how attachments are downloaded from Discord's CDN, categorized by MIME type, and prepared for consumption by the LLM. The process includes temporary file storage, content extraction for text files, and image path aggregation for vision-enabled models.

For information about how the LLM consumes processed attachments, see [[Core Architecture & Message Pipeline]]. For details on the message classification that triggers attachment processing, see [[Admin & Utility Commands]].

---

## Attachment Processing Pipeline

The attachment processing system follows a two-stage pipeline: first downloading files from Discord to temporary storage, then digesting them into categorized data structures suitable for LLM consumption.

### High-Level Flow Diagram

```mermaid
flowchart TB
    DiscordMsg["Discord Message<br/>with Attachments"]
    ExtractMeta["get_message_attachments()<br/>Extract metadata"]
    
    DownloadFunc["download_attachments()<br/>SAM/discord_functions/utility/<br/>download_discord_attachments.py:28"]
    
    subgraph Download["Download Stage"]
        ParseMIME["parse_mime_type()<br/>utility_scripts/utility.py:18"]
        HTTPGet["requests.get()<br/>Stream download"]
        TempStore["attachments_temp/<br/>Temporary storage"]
    end
    
    DigestFunc["digest_attachments()<br/>SAM/discord_functions/utility/<br/>download_discord_attachments.py:68"]
    
    subgraph Digest["Digest Stage"]
        CheckType{"media_type?"}
        ExtractText["Read text content<br/>with charset encoding"]
        GatherImages["Collect image paths"]
        Cleanup["os.remove()<br/>Delete temp files"]
    end
    
    Output["Return:<br/>text_data: list[str]<br/>image_data: list[Path]"]
    
    DiscordMsg --> ExtractMeta
    ExtractMeta --> DownloadFunc
    DownloadFunc --> ParseMIME
    ParseMIME --> HTTPGet
    HTTPGet --> TempStore
    
    TempStore --> DigestFunc
    DigestFunc --> CheckType
    CheckType -->|"text"| ExtractText
    CheckType -->|"image"| GatherImages
    ExtractText --> Cleanup
    GatherImages --> Cleanup
    Cleanup --> Output
```

**Sources:** 
- [SAM/discord_functions/utility/download_discord_attachments.py:28-65](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/download_discord_attachments.py#L28-L65)
- [SAM/discord_functions/utility/download_discord_attachments.py:68-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/download_discord_attachments.py#L68-L95)
- [SAM/utility_scripts/utility.py:18-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L18-L35)

---

## Download Mechanism

The `download_attachments()` function retrieves files from Discord's CDN and stores them temporarily on the local filesystem.

### Function Signature and Return Type

```python
def download_attachments(message_attachments: list) -> dict
```

The function accepts a list of attachment dictionaries containing:
- `filename`: The original file name
- `type`: MIME type string (e.g., `"text/plain; charset=utf-8"`)
- `attachment_url`: CDN URL for download

Returns a dictionary mapping filenames to attachment metadata:

| Key | Type | Description |
|-----|------|-------------|
| `filepath` | `Path` | Location in `attachments_temp/` directory |
| `mediatype` | `str` | Top-level MIME type (e.g., `"text"`, `"image"`) |
| `mediasubtype` | `str` | MIME subtype (e.g., `"plain"`, `"png"`) |
| `params` | `dict[str, str]` | MIME parameters (e.g., `{"charset": "utf-8"}`) |

### Download Implementation Details

The download process uses streaming HTTP requests to handle large files efficiently:

```mermaid
graph TB
    Start["download_attachments(message_attachments)"]
    EmptyCheck{"attachments<br/>empty?"}
    ForLoop["For each attachment"]
    ParseMIME["parse_mime_type(attachment['type'])"]
    
    HTTPRequest["requests.get(attach_url,<br/>headers=HEADERS,<br/>stream=True)"]
    
    StreamWrite["Stream chunks to file<br/>(8192 byte chunks)"]
    BuildDict["Build attachment_data dict<br/>{filepath, mediatype,<br/>mediasubtype, params}"]
    
    ErrorHandle["Log error and continue"]
    Return["Return gathered_attachments dict"]
    
    Start --> EmptyCheck
    EmptyCheck -->|Yes| Return
    EmptyCheck -->|No| ForLoop
    ForLoop --> ParseMIME
    ParseMIME --> HTTPRequest
    HTTPRequest -->|Success| StreamWrite
    HTTPRequest -->|RequestException| ErrorHandle
    StreamWrite --> BuildDict
    ErrorHandle --> ForLoop
    BuildDict --> ForLoop
    ForLoop --> Return
```

**Key Implementation Details:**

- **Headers:** Uses `USER_AGENT` from environment variables and `Accept-Language` header [download_discord_attachments.py:17-20](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/download_discord_attachments.py#L17-L20)
- **Temporary Directory:** `attachments_temp/` created relative to the module location [download_discord_attachments.py:23-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/download_discord_attachments.py#L23-L25)
- **Error Handling:** Individual download failures are logged but do not halt processing [download_discord_attachments.py:60-62](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/download_discord_attachments.py#L60-L62)
- **Streaming:** Files are written in 8192-byte chunks to minimize memory usage [download_discord_attachments.py:47-49](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/download_discord_attachments.py#L47-L49)

**Sources:**
- [SAM/discord_functions/utility/download_discord_attachments.py:28-65](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/download_discord_attachments.py#L28-L65)
- [SAM/discord_functions/utility/download_discord_attachments.py:17-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/download_discord_attachments.py#L17-L25)

---

## MIME Type Parsing

The `parse_mime_type()` utility function decomposes MIME type strings into structured components for processing decisions.

### MimeType Data Structure

```python
class MimeType(NamedTuple):
    media_type: str       # e.g., "text", "image"
    media_subtype: str    # e.g., "plain", "png"
    params: dict[str, str] # e.g., {"charset": "utf-8"}
```

### Parsing Logic

The parser handles RFC 2045 MIME type format: `type/subtype; parameter=value`

**Example Transformations:**

| Input MIME String | media_type | media_subtype | params |
|-------------------|------------|---------------|--------|
| `"text/plain; charset=utf-8"` | `"text"` | `"plain"` | `{"charset": "utf-8"}` |
| `"image/png"` | `"image"` | `"png"` | `{}` |
| `"text/html; charset=utf-8; boundary=abc123"` | `"text"` | `"html"` | `{"charset": "utf-8", "boundary": "abc123"}` |

The parser splits on semicolons to extract parameters, then partitions each parameter on `=` to build the dictionary [utility.py:25-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/utility.py#L25-L35).

**Sources:**
- [SAM/utility_scripts/utility.py:6-35](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/utility_scripts/utility.py#L6-L35)

---

## Attachment Digestion

The `digest_attachments()` async function processes downloaded files into LLM-consumable formats based on media type.

### Code Entity Relationships

```mermaid
graph LR
    DigestFunc["digest_attachments(message_attachments)"]
    
    TextData["text_data: list[str]"]
    ImageData["image_data: list[Path]"]
    
    FileIter["Iterate gathered_attachments dict"]
    TypeSwitch{"media_type"}
    
    ImageCheck["mediatype == 'image'<br/>AND<br/>mediasubtype in<br/>['png', 'jpeg', 'webp']"]
    ImageAppend["image_data.append(file_path)"]
    
    TextCheck["mediatype == 'text'"]
    ReadFile["file_path.open('r',<br/>encoding=charset,<br/>errors='replace')"]
    FormatCode["Wrap in code fence:<br/>```filename<br/>content<br/>```"]
    TextAppend["text_data.append(text_string)"]
    
    Cleanup["os.remove(file_path)"]
    ReturnTuple["return (text_data, image_data)"]
    
    DigestFunc --> FileIter
    FileIter --> TypeSwitch
    TypeSwitch --> ImageCheck
    TypeSwitch --> TextCheck
    ImageCheck -->|Yes| ImageAppend
    TextCheck -->|Yes| ReadFile
    ReadFile --> FormatCode
    FormatCode --> TextAppend
    ImageAppend --> Cleanup
    TextAppend --> Cleanup
    Cleanup --> ReturnTuple
    ReturnTuple --> TextData
    ReturnTuple --> ImageData
```

**Sources:**
- [SAM/discord_functions/utility/download_discord_attachments.py:68-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/download_discord_attachments.py#L68-L95)

### Supported File Types

The system categorizes files into two processing paths:

**Image Files (Vision Input):**

| Media Subtype | Extension | Processing |
|---------------|-----------|------------|
| `png` | `.png` | Path added to `image_data` list |
| `jpeg` | `.jpg`, `.jpeg` | Path added to `image_data` list |
| `webp` | `.webp` | Path added to `image_data` list |

Images are not read into memory; only their `Path` objects are collected for later use by vision-capable models [download_discord_attachments.py:78-79](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/download_discord_attachments.py#L78-L79).

**Text Files (Context Injection):**

| Media Type | Processing |
|------------|------------|
| `text/*` | Content extracted with charset encoding |

Text files are read entirely into memory and formatted as markdown code blocks:

```
```filename
<file contents>
```
```

The charset encoding is extracted from MIME parameters (defaults to `utf-8`), and the `errors='replace'` strategy ensures malformed bytes don't crash the process [download_discord_attachments.py:82-90](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/download_discord_attachments.py#L82-L90).

**Sources:**
- [SAM/discord_functions/utility/download_discord_attachments.py:78-90](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/download_discord_attachments.py#L78-L90)

---

## File System Management

### Temporary Storage Architecture

```mermaid
graph TB
    ParentDir["Module Directory:<br/>SAM/discord_functions/utility/"]
    TempPath["attachments_temp/<br/>(auto-created)"]
    
    Download["download_attachments()<br/>writes files here"]
    Digest["digest_attachments()<br/>reads and deletes files"]
    
    File1["user_upload.txt"]
    File2["screenshot.png"]
    File3["data.csv"]
    
    Removal["os.remove(file_path)<br/>After processing"]
    
    ParentDir --> TempPath
    TempPath --> File1
    TempPath --> File2
    TempPath --> File3
    
    Download --> File1
    Download --> File2
    Download --> File3
    
    File1 --> Digest
    File2 --> Digest
    File3 --> Digest
    
    Digest --> Removal
```

**Directory Initialization:**
- The `attachments_temp/` directory is created on module import if it doesn't exist [download_discord_attachments.py:23-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/download_discord_attachments.py#L23-L25)
- Path resolution is relative to the module file location using `Path(__file__).resolve().parent`
- The directory is listed in `.gitignore` to prevent committing temporary files

**Cleanup Strategy:**
- Files are deleted immediately after processing in `digest_attachments()` [download_discord_attachments.py:93](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/download_discord_attachments.py#L93)
- Each file is removed individually during iteration, so partial failures don't leave orphaned files
- No background cleanup tasks are needed since lifecycle is request-scoped

**Sources:**
- [SAM/discord_functions/utility/download_discord_attachments.py:23-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/download_discord_attachments.py#L23-L25)
- [SAM/discord_functions/utility/download_discord_attachments.py:93](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/download_discord_attachments.py#L93)

---

## Integration with Message Processing

### Integration Points

The attachment processing system integrates into the broader message pipeline at two key points:

1. **Classification Stage:** The `classify_request()` function detects attachments and returns `"attachment"` as the request type when `message.attachments` is non-empty
2. **LLM Invocation:** Processed attachments are passed to `sam_message()` which routes to either `sam_converse()` or `sam_converse_files()` based on whether `text_data` exists

```mermaid
sequenceDiagram
    participant Discord
    participant Router as message_router.py
    participant Classifier as classify_request()
    participant Downloader as download_attachments()
    participant Digester as digest_attachments()
    participant SAM as sam_message()
    participant LLM as Ollama

    Discord->>Router: Message with attachments
    Router->>Classifier: classify_request(message)
    Classifier-->>Router: "attachment"
    
    Router->>Downloader: download_attachments(attachments)
    Downloader-->>Router: gathered_attachments dict
    
    Router->>Digester: await digest_attachments(gathered)
    Digester-->>Router: (text_data, image_data)
    
    Router->>SAM: sam_message(prompt, text_data, image_data)
    
    alt text_data exists
        SAM->>LLM: sam_converse_files(prompt, text_data, image_data)
    else no text_data
        SAM->>LLM: sam_converse(prompt)
    end
    
    LLM-->>SAM: Response
    SAM-->>Router: Response
    Router-->>Discord: Send response
```

**Processing Flow:**

1. **Detection:** Attachments are detected in the message object [classify_request checks message.attachments]
2. **Download:** `download_attachments()` fetches files synchronously and returns metadata dict
3. **Digestion:** `await digest_attachments()` processes files asynchronously into categorized lists
4. **LLM Routing:**
   - If `text_data` list is non-empty: `sam_converse_files(prompt, text_data, image_data)` is called
   - If `text_data` is empty: `sam_converse(prompt)` is called with image context only
5. **Cleanup:** Files are deleted during digestion, before LLM invocation

**Sources:**
- [SAM/discord_functions/utility/download_discord_attachments.py:28-95](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/download_discord_attachments.py#L28-L95)

---

## Usage Example

The `/analyze` command demonstrates attachment processing in practice:

```mermaid
graph LR
    Command["/analyze message_id"]
    Fetch["fetch_message(msg_id)"]
    GetAttach["get_message_attachments(message)"]
    Download["download_attachments(attachments)"]
    Analyze["analyze_message(message)<br/>Log details to console"]
    
    Command --> Fetch
    Fetch --> GetAttach
    GetAttach --> Download
    Download --> Analyze
```

The command extracts attachment metadata including filename, content type, and URL, then downloads and logs details [analyze.py:13-41](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/analyze.py#L13-L41).

**Sources:**
- [SAM/discord_functions/cogs/slash_commands/analyze.py:13-63](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/cogs/slash_commands/analyze.py#L13-L63)

---

## Error Handling

### Download Phase Errors

| Exception Type | Handling Strategy | Impact |
|----------------|-------------------|--------|
| `requests.RequestException` | Log error, continue with remaining attachments | Individual file failures don't abort processing |
| Network timeout | Handled by requests library defaults | May cause slow response times |
| Invalid URL | Caught by `RequestException` | Skipped, logged |

**Implementation:** [download_discord_attachments.py:60-62](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/download_discord_attachments.py#L60-L62)

### Digest Phase Errors

| Error Condition | Handling Strategy |
|-----------------|-------------------|
| Encoding errors | `errors='replace'` replaces invalid bytes with placeholder | 
| Missing file | Would raise `FileNotFoundError` (not explicitly caught) |
| Permission errors | Would raise `PermissionError` (not explicitly caught) |

Text file reading uses `errors='replace'` to handle encoding issues gracefully [download_discord_attachments.py:86](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/download_discord_attachments.py#L86), replacing undecodable bytes with Unicode replacement characters rather than crashing.

**Sources:**
- [SAM/discord_functions/utility/download_discord_attachments.py:60-62](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/download_discord_attachments.py#L60-L62)
- [SAM/discord_functions/utility/download_discord_attachments.py:86](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/download_discord_attachments.py#L86)

---

## Key Configuration

### Environment Variables

| Variable | Purpose | Used In |
|----------|---------|---------|
| `USER_AGENT` | HTTP request header for Discord CDN | `HEADERS` dict [download_discord_attachments.py:18](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/download_discord_attachments.py#L18) |

### File System Paths

| Path | Type | Purpose |
|------|------|---------|
| `attachments_temp/` | Directory | Temporary storage for downloaded files |
| `parent_dir / 'attachments_temp'` | Relative path | Auto-created on module load |

**Sources:**
- [SAM/discord_functions/utility/download_discord_attachments.py:17-25](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/discord_functions/utility/download_discord_attachments.py#L17-L25)

---
