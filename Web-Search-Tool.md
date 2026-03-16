# Web Search Tool

## Overview

The Web Search Tool provides SAM with the ability to search the internet for information requested by users. The tool uses Google Custom Search API to perform web searches and return relevant results.

> **Note:** The web search tool is currently **disabled**. The tool code exists but is not actively wired into the LLM pipeline. The search routes in the pipeline fall back to default chat behavior.

## Architecture

The web search system consists of two main components:

1. **Search Request Detection** (`search_determinator/`): Determines if a user's message is a search request using regex pattern matching
2. **Internet Tool** (`internet_tool.py`): Executes the actual web search via Google Custom Search API

## Search Request Detection

The `is_search_request` function in the search determinator module analyzes user messages to determine if they contain a web search intent. It uses a library of regex patterns defined in `search_patterns.json`.

### Pattern Categories

The search patterns are organized into categories that match common search query formats:
- Direct search commands ("search for", "look up", "find")
- Question patterns ("what is", "how do", "when did")
- Information requests ("tell me about", "I want to know")

**Sources:** [SAM/tools/web_search/search_determinator/search_patterns.json](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/web_search/search_determinator/search_patterns.json)

## Internet Tool Integration

The `llm_internet_search` function in `internet_tool.py` orchestrates the search process:

1. Receives the user's search query
2. Calls Google Custom Search API with the query
3. Returns structured results to the LLM for natural language response generation

### Configuration

| Variable | Purpose |
|----------|---------|
| `GOOGLE_SEARCH_API_KEY` | API key for Google Custom Search |
| `GOOGLE_SEARCH_ENGINE_ID` | Custom Search Engine identifier |

**Sources:** [SAM/tools/web_search/internet_tool.py](https://github.com/EvanSkiStudios/Smoke-And-Mirrors-AI/blob/main/SAM/tools/web_search/internet_tool.py)

## Current Status

The web search tool is currently disabled in the LLM pipeline. In `llm_pipeline.py`, the search route contains a comment noting that "all of the tools are old and outdated and need rewritten." When a search request is detected, the pipeline falls back to the default chat response instead of executing the search.

See [[LLM Pipeline Orchestration]] for details on how request routing works in the pipeline.
