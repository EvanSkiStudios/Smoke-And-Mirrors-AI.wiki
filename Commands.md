Commands are issued like so: `$s <command>`

## Help
Displays an overview of the available commands and a small description of their uses
<details>
  <summary>Code</summary>
  
```py
class MyHelpCommand(commands.HelpCommand):
    async def send_bot_help(self, mapping):
        help_message = """
For Full documentation see: [The Github Repo](<https://github.com/EvanSkiStudios/sam_ai_assistant>)
Commands are issued like so: `$s <command> <argument>`
```Here are my commands:
"""
        for cog, commands_list in mapping.items():
            for command in reversed(commands_list):
                help_message += f"`{command.name}` - {command.help or 'No description'}\n"
        help_message += "```"
        await self.get_destination().send(help_message)
```
</details>

## ChangeStatus
Debug command to change the Discord activity status of the bot
<details>
	<summary>Code</summary>

```py
@client.command(help="Changes Status Presence")
async def changestatus(ctx):
    print(f"Command issued: Change Status")

    new_activity_status = set_activity()
    await client.change_presence(activity=new_activity_status)

    print(f"Changed Status to: {new_activity_status}")

    await ctx.send("Changed Status")
```
</details>

## ClearHistory
Removes all conversation History between you and Flukebot
<details>
	<summary>Code</summary>
	
```py
@client.command(help="Removes all Conversation History between you and FlukeBot")
async def clearhistory(ctx):
    print(f"Command issued: clearhistory")
    user = ctx.author.name

    outcome = convo_delete_history(user)
    outcome_message = "Unknown Error, Try again later!"

    if outcome == 1:
        print(f"Deleted Conversation history for {user}")
        outcome_message = f"Deleted Conversation history for {user}"

    if outcome == -1:
        print(f"No Conversation history for {user}")
        outcome_message = f"No Conversation history for {user}"

    await ctx.send(outcome_message)
```

```py
def convo_delete_history(username):
    user_conversation_memory_file = os.path.join(memories_location, f"{username}.json")

    if os.path.exists(user_conversation_memory_file):
        os.remove(user_conversation_memory_file)
        return 1
    else:
        return -1
```
</details>

## SaveHistory
Allows messages you send to SAM to be saved and used to recall information about conversation history.  
See [Memory Info](https://github.com/EvanSkiStudios/flukebot/sam_ai_assistant/Memory-Info) for more information.
<details>
	<summary>Code</summary>
	
```py
@client.command(help="Allows Conversation History between you and SAM to be saved")
async def savehistory(ctx):
    print(f"Command issued: SaveHistory")
    user = ctx.author.id

    information_message = """
In order to save conversation history I require consent to save your discord messages.
Only the messages you send to me will be saved and only used to remember details and conversation history.
Your conversation history is never sold or given to anyone or any 3rd party.
At any point you can run the command "$s clearhistory" to remove your conversation history.
Please send me a DM with "save history" to opt in. or "delete history" to opt out.
"""
    await ctx.reply(ctx.author.mention + information_message)
```
</details>  
