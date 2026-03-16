# Admin & Utility Commands

## Overview

SAM provides several administrative and utility slash commands for server management and bot control. These commands are primarily restricted to administrators or the master user.

## Command Reference

### /neuralize

Clears the message history cache for the current channel, effectively "wiping SAM's memory" of the conversation.

- **Access:** Admin only
- **Effect:** Calls `clear_channel_cache(channel_id)` to remove cached messages
- **Use Case:** Reset conversation context when SAM's responses become confused or when starting a fresh topic

### /delete

Deletes a specified number of recent messages from the channel.

- **Access:** Admin only
- **Parameters:** `count` - Number of messages to delete
- **Effect:** Bulk deletes messages using Discord's purge functionality

### /analyze

Provides analytical information about the current channel or conversation state.

- **Access:** Admin only
- **Effect:** Returns diagnostic information about cache state and bot status

### /parrot

Makes SAM repeat a specified message exactly as provided.

- **Access:** Admin only
- **Parameters:** `message` - The text to repeat
- **Effect:** Sends the provided text as a bot message

### /status

Displays SAM's current operational status including uptime, cache statistics, and configuration details.

- **Access:** All users
- **Effect:** Returns an embed with bot status information

## Access Control Pattern

Admin commands check the user's ID against the `MASTER_USER_ID` configuration value or verify Discord server permissions before executing. Commands that fail access checks respond with an appropriate error message.

See [[Discord Commands & Slash Commands]] for the complete command system overview.
