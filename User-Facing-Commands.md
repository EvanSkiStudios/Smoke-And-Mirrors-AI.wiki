# User-Facing Commands

## Overview

SAM provides several user-facing commands accessible to all server members. These commands enable interaction with SAM's tools and features.

## Slash Commands

### /tts

Generates text-to-speech audio using the ElevenLabs API.

- **Access:** All users
- **Parameters:** `text` - The text to convert to speech
- **Effect:** Generates an audio file and sends it as a Discord attachment
- **Dependency:** Requires valid `ELEVENLABS_API_KEY` in environment

See [[Text-to-Speech (ElevenLabs)]] for detailed TTS system documentation.

### /search (Disabled)

Performs a web search using Google Custom Search API.

- **Access:** All users
- **Status:** Currently **disabled**
- **Parameters:** `query` - The search query
- **Note:** Falls back to default chat behavior when invoked

### /weather (Disabled)

Retrieves weather information for a specified location.

- **Access:** All users
- **Status:** Currently **disabled**
- **Parameters:** `city` (optional), `state` (optional)
- **Note:** Falls back to default chat behavior when invoked

See [[Weather Search Tool]] for the weather system architecture.

### /help

Displays a help message listing available commands and their descriptions.

- **Access:** All users
- **Effect:** Sends an embed with command documentation

## Prefix Commands

SAM also supports traditional prefix-based commands using the `$s` prefix:

### $s ping

Tests bot responsiveness.

- **Effect:** Responds with "Pong!" to verify the bot is online

### $s test

Runs a basic self-test to verify bot functionality.

- **Effect:** Performs internal diagnostics and reports results

## Natural Language Triggers

In addition to explicit commands, SAM responds to natural language triggers:

- **Direct mentions:** @SAM triggers a response
- **TTS prefix:** Messages starting with `(tts)` trigger text-to-speech generation
- **DM messages:** Direct messages to SAM always trigger a response

See [[Message Routing & Filtering]] for details on how message triggers work.
