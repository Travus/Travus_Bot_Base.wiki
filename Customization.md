# Customization

For additional customization of features that come with the bot base, the code can be edited. I will not go very in-depth on this, as it is expected you know what you are doing if you are going to do so. Some simple examples of this I image are going to be wanted are listed below.

<br>

### Changing Requirements for Existing Commands  
Are you unhappy with the existing requirements? Do you want to restrict module loading to bot owner only? Do you want to let server administrators set default modules and prefix? Use manage server or a role instead of administrator for some commands? Let everyone see the module list? Well, you can do any of these things, and much more!

Simply go to the [core commands file](https://github.com/Travus/Travus_Bot_Base/blob/main/core_commands.py) and locate the command in question. Above the command you will find decorators that set the requirements, such as `@commands.is_owner()`. Here you can simply add, remove or change the requirements by using [Discord.py checks](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#checks). If the command has subcommands, make sure you make sure the checks are also replaced for the subcommands.

<br>

### Replacing the Long Output Handler
When command output is too long for a Discord message, the bot uploads it as a text file by default. This is currently used by the `eval` command and may be used by other commands in the future. You can replace this behavior with your own implementation, for example to upload to a paste service instead.

The handler is stored as `bot.send_long_text` and can be reassigned to any async function matching the signature `async def(ctx: Context, text: str) -> None`. For example, you could override it in your module's `setup()` function:

```python
async def my_paste_handler(ctx, text):
    """Your custom paste handler for long messages."""
    if len(text) <= 1950:
        await ctx.send(f"```py\n{text}\n```")
    else:
        url = await upload_to_my_paste_service(text)
        await ctx.send(url)

async def setup(bot):
    bot.send_long_text = my_paste_handler
```

The default implementation ([link](https://github.com/Travus/Travus_Bot_Base/blob/main/travus_bot_base.py#L792)) sends text as a `` ```py `` code block if it fits, otherwise uploads it as an `output.txt` file:

```python
async def send_long_text(ctx: Context, text: str) -> None:
    """Send text as a code block if short enough, otherwise upload as a .txt file."""
    if len(text) <= 1950:
        await ctx.send(f"```py\n{text}\n```")
    else:
        file = discord.File(io.BytesIO(text.encode()), filename="output.txt")
        await ctx.send("Output too long, uploaded as file.", file=file)
```

<br>

### Set Custom Status Message
Do you want to set a custom status message instead of it's prefix? You can do that if you want.

This needs to be changed near the end of the `on_ready` section in the main file ([link](https://github.com/Travus/Travus_Bot_Base/blob/2b74c022d6b7553005b17b0efa14ea9a9663d1cc/main.py#L195)). How to set the status is described in the [Discord.py documentation](https://discordpy.readthedocs.io/en/latest/faq.html#how-do-i-set-the-playing-status). Secondly you need to remove the line that changes the status when the prefix is changed in the prefix command in the core_commands file ([link](https://github.com/Travus/Travus_Bot_Base/blob/2b74c022d6b7553005b17b0efa14ea9a9663d1cc/core_commands.py#L101)).

