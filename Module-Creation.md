# Module Creation
This page will walk you through the basics of making a module to add extra functionality. It will go over how to add usage information to your commands, how to make your commands compatible with the [help](Commands#help-commands) command, how to make your module command compatible with the [about](Commands#view-module--bot-information) and [usage](Commands#help-commands) commands, and just the general setup of how to create modules.

### Foreword
Creating modules and custom functionality within them will require knowledge of both [Python](https://www.python.org/) ([docs](https://docs.python.org/3/)) and [discord.py](https://github.com/Rapptz/discord.py) ([docs](https://discordpy.readthedocs.io/en/latest/)). If you are out for something easier, then the Travus Bot Base is not what you are looking for. In this case I would recommend a different bot that does what you need. If you are looking for some light customizable commands, then take a look at [Dyno](https://dyno.gg/), and see if that works for you.

If you do not have Python and discord.py knowledge, but wish to learn the two then there are discord servers dedicated to both, namely the [Python server]( https://discord.gg/r3sSKJJ) and the [discord.py server](https://discord.gg/r3sSKJJ). Please note that the discord.py server will likely not offer you any help unless you have at least basic knowledge of Python. Also, please do not bother either of these servers with Travus Bot Base specific issues, rather address these to me via [this contact info](Home#contact--credits).

This page will split the module creation process into 4 steps, step 0 through 3. Feel free to also look at the [core_commands](https://github.com/Travus/Travus_Bot_Base/blob/main/core_commands.py) file to see how it is implemented, since it is a module under the hood as well.
* [Step 0: Commands we wish to add](#step-0-commands-we-wish-to-add)
* [Step 1: Creating a Cog & Making It Loadable](#step-1-creating-a-cog--making-it-loadable)
* [Step 2: Add Command Help & Usage Information](#step-2-add-command-help--usage-information)
* [Step 3: Add module about and usage information](#step-3-add-module-about--usage-information)

<br>

### Step 0: Commands We Wish To Add
The following are the commands we wish to add via our imaginary module. We wish to add 3 commands:  
 1) A `ping `command that simply responds with `Pong!` when used.
 2) A `greet` command that takes another member as an argument, and sends a message greeting them.
 3) A `say` command that only can be used by admins, sending a word in any channel as the bot.

We use typing on the arguments in the `greet` and `say` commands to automatically check if the arguments are valid members or text channels. If they are not, the command will fail and not be run. We are using the [GlobalTextChannel](Documentation#class-globaltextchannel) class for the `say` command, which will give us any kind of text channel, including users, who also can be send messages to in the form of direct messages.

Since we are limiting the `say` command to administrators we're not going to add any extra checks in place to deny them sending direct messages to other users via the bot. If we did want to, we could use the [send_in_global_channel](Documentation#await-send_in_global_channelctx-channel-msg-other_dms) function to manage the message sending, as it can enable and disable sending to foreign direct messages.  
```python
from discord.ext import commands
from discord import Member
from travus_bot_base import GlobalTextChannel

@commands.command(name="ping")
async def ping(ctx):
    await ctx.send("Pong!")

@commands.command(name="greet")
async def greet(ctx, other: Member):
    await ctx.send(f"{ctx.author.mention} greets {other.mention}!")

@commands.has_permissions(administrator=True)
@commands.command(name="say")
async def say(ctx, word, channel: GlobalTextChannel = None):
    if channel is None:
        channel = ctx.channel
    await channel.send(word)
```

<br>

### Step 1: Creating a Cog & Making It Loadable
In the following code block, we have moved the loose commands into a [cog](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Cog). Cogs are groups of commands and allow you to keep state between different commands. This is technically not a requirement for modules, but we will turn the loose commands into a cog regardless in this example as it makes them a bit easier to manage. We will also add a `__init__` method to our cog, adding the bot as a variable for later use, even though we technically aren't using it in the commands we are adding here.

We also added 2 new functions, `setup` and `teardown`, which are called when the module is loaded and unloaded. Having these functions allows us to load the module. Inside them we are loading and unloading the cog, which adds the commands within it. If you do not use cogs, you need to load the commands inside these functions instead.
```python
from discord.ext import commands
from discord import Member
from travus_bot_base import GlobalTextChannel

def setup(bot):
    bot.add_cog(SampleCog(bot))

def teardown(bot):
    bot.remove_cog("SampleCog")

class SampleCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @commands.command(name="ping")
    async def ping(self, ctx):
        await ctx.send("Pong!")
    
    @commands.command(name="greet")
    async def greet(self, ctx, other: Member):
        await ctx.send(f"{ctx.author.mention} greets {other.mention}!")
    
    @commands.has_permissions(administrator=True)
    @commands.command(name="say")
    async def say(self, ctx, word, channel: GlobalTextChannel = None):
        if channel is None:
            channel = ctx.channel
        await channel.send(word)
```

<br>

### Step 2: Add Command Help & Usage Information
In the following code block, we have added `usage` in addition to `name` in the command decorator for the greet and say commands. This info will be displayed when the commands are used without the arguments, or if the arguments are invalid and cannot be converted into the correct objects. The ping command doesn't take any arguments and cannot fail, so a usage here is not needed.

Additionally we have added [add_command_help](Documentation#add_command_helpcommand-category-restrictions-examples) and [remove_command_help](Documentation#remove_command_helpcommand) function calls into the `setup` and `teardown` functions to add help entries to our commands. Lastly, we have added doc-strings to the command functions, these doc-strings are used by the help command as a command description.

The [add_command_help](Documentation#add_command_helpcommand-category-restrictions-examples) function takes 4 arguments. The first is a reference to the command the help entry is for. Make sure to pass a reference, not call the function. The second argument is the category in the help command the command should appear in. The next is a dictionary that defines restrictions the command has. For the `say` command we define that there is a permission restriction for "Administrator" to indicate that the administrator permission is required. For more information on restrictions, see the [documentation](Documentation#add_command_helpcommand-category-restrictions-examples).

Lastly the last argument is a list of strings that complete the command. In this case `ping` takes no arguments, so a empty string is enough. For the `greet` command, a user is required as an argument for the command to work, as an example we pass "travus", since `greet travus` would be a valid command. Lastly for the `say` command, we pass along 2 examples, one that just says "Hey!" and one that says "Hello!" and also defines a channel since that is an optional argument.

The [remove_command_help](Documentation#remove_command_helpcommand) can take either the name of a command, a reference to a command similar to [add_command_help](Documentation#add_command_helpcommand-category-restrictions-examples), a list thereof, or a reference to a [cog](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Cog). In this case, since we are using [cogs](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Cog) we can use the latter, and it will remove the help entries for all commands in the cog.
```python
from discord.ext import commands
from discord import Member
from travus_bot_base import GlobalTextChannel

def setup(bot):
    bot.add_cog(SampleCog(bot))
    bot.add_command_help(SampleCog.ping, "My Commands", None, [""])
    bot.add_command_help(SampleCog.greet, "My Commands", None, ["travus"])
    bot.add_command_help(SampleCog.say, "My Commands", {"perms": ["Administrator"]},
                         ["Hey!", "Hello! general_chat"])

def teardown(bot):
    bot.remove_cog("SampleCog")
    bot.remove_command_help(SampleCog)

class SampleCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @commands.command(name="ping")
    async def ping(self, ctx):
        """This command simply returns your message with 'Pong!'"""
        await ctx.send("Pong!")
    
    @commands.command(name="greet", usage="<OTHER USER>")
    async def greet(self, ctx, other: Member):
        """This command greets another user, mentioning both of you."""
        await ctx.send(f"{ctx.author.mention} greets {other.mention}!")
    
    @commands.has_permissions(administrator=True)
    @commands.command(name="say", usage="<MESSAGE> (CHANNEL)")
    async def say(self, ctx, word, channel: GlobalTextChannel = None):
        """This command sends a word as the bot, optionally in another channel."""
        if channel is None:
            channel = ctx.channel
        await channel.send(word)
```

<br>

### Slash Commands
Slash commands work the same way as prefix commands from a module perspective — add them to the cog, give them doc-strings, and register them with `add_command_help`. The `add_command_help` function accepts both `discord.app_commands.Command` and `discord.app_commands.Group` objects alongside prefix commands. Slash commands do not use `usage` strings; instead, their argument descriptions are defined directly on the parameters using `discord.app_commands.describe`. Slash commands also do not appear in the prefix help command list, but they do appear when the user requests help for them by name.

```python
from discord import app_commands, Interaction
from discord.ext import commands

def setup(bot):
    bot.add_cog(SampleCog(bot))
    bot.add_command_help(SampleCog.ping, "My Commands", None, [""])       # prefix
    bot.add_command_help(SampleCog.slash_ping, "My Commands", None, [""]) # slash

def teardown(bot):
    bot.remove_cog("SampleCog")
    bot.remove_command_help(SampleCog)  # removes both prefix and slash entries

class SampleCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @commands.command(name="ping")
    async def ping(self, ctx):
        """This command simply returns your message with 'Pong!'"""
        await ctx.send("Pong!")

    @app_commands.command(name="ping", description="Returns 'Pong!'")
    async def slash_ping(self, interaction: Interaction):
        """This command simply returns your message with 'Pong!'"""
        await interaction.response.send_message("Pong!")
```

<br>

### Step 3: Add Module About & Usage Information
In the following code block we have added a [add_module](Documentation#add_modulename-author-usage-description-additional_credits-image_link) and [remove_module](Documentation#remove_modulename) function call to the `setup` and `teardown` functions. We have also created a new function we called `usage` inside our [cog](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Cog), although if it is inside a [cog](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Cog) or not is not important. The name is also not important for this function, all that is important is that it takes no arguments, and returns either a string or a [discord.Embed](https://discordpy.readthedocs.io/en/latest/api.html?#discord.Embed). This function is used by the [add_module](Documentation#add_modulename-author-usage-description-additional_credits-image_link) function.

The [add_module](Documentation#add_modulename-author-usage-description-additional_credits-image_link) function takes 6 argument, of which all but the first 2 are optional. The first argument is the name of the module. The second argument is a string that tells users who created the module, this supports `\n` and `\t`, and should optimally list 1 author per line.

The third argument should be the reference to a function (*again, not a function call, but the function itself*) that takes no inputs and returns either a string, or a [discord.Embed](https://discordpy.readthedocs.io/en/latest/api.html?#discord.Embed). This function should return information about how to use the module. In our case, this is why we created the `usage` function. The fourth argument should be a description of the module. The fifth module is similar to the second, and is meant to give additional credits, for instance to artists who made art for the module, or similar. The last argument can be a link to an image, which will be shown in the module's about entry.

The [remove_module](Documentation#remove_modulename) just required the name of the module that you with to remove, in our case this is "Sample Module", since that is what we called it in the [add_module](Documentation#add_modulename-author-usage-description-additional_credits-image_link) function.
```python
from discord.ext import commands
from discord import Member
from travus_bot_base import GlobalTextChannel

def setup(bot):
    bot.add_cog(SampleCog(bot))
    bot.add_command_help(SampleCog.ping, "My Commands", None, [""])
    bot.add_command_help(SampleCog.greet, "My Commands", None, ["travus"])
    bot.add_command_help(SampleCog.say, "My Commands", {"perms": ["Administrator"]},
                         ["Hey!", "Hello! general_chat"])
    bot.add_module("Sample Module", "All code:\n\ttravus", SampleCog.usage,
                   "This module has some sample commands.")

def teardown(bot):
    bot.remove_cog("SampleCog")
    bot.remove_command_help(SampleCog)
    bot.remove_module("Sample Module")

class SampleCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @staticmethod
    def usage():
        return "Use the help command for details on how to use the module's commands."

    @commands.command(name="ping")
    async def ping(self, ctx):
        """This command simply returns your message with 'Pong!'"""
        await ctx.send("Pong!")
    
    @commands.command(name="greet", usage="<OTHER USER>")
    async def greet(self, ctx, other: Member):
        """This command greets another user, mentioning both of you."""
        await ctx.send(f"{ctx.author.mention} greets {other.mention}!")
    
    @commands.has_permissions(administrator=True)
    @commands.command(name="say", usage="<MESSAGE> (CHANNEL)")
    async def say(self, ctx, word, channel: GlobalTextChannel = None):
        """This command sends a word as the bot, optionally in another channel."""
        if channel is None:
            channel = ctx.channel
        await channel.send(word)
```

<br>

The code above would now be loadable as a module and support the [help command](Commands#help-commands), the [about command](Commands#view-module--bot-information), the [usage command](Commands#help-commands) and if a command is used with missing arguments, or the arguments cannot be understood, it will post the expected syntax or the command.

<br>

### Declaring Module Dependencies
If your module relies on another module being loaded first, for example because it uses commands, helpers, or state the other module registers on the bot, you can declare this in `setup` by calling [check_dependencies](Documentation#check_dependenciesdependencies). The function raises a [DependencyError](Documentation#class-dependencyerror) listing any modules that are not currently loaded, which prevents your module from loading until they are.

```python
import travus_bot_base as tbb

async def setup(bot: tbb.TravusBotBase):
    bot.check_dependencies(["othermod"])
    await bot.add_cog(MyCog(bot))
    bot.add_module("My Module", "All code:\n\ttravus", MyCog.usage,
                   "This module depends on othermod.")
```

When loading default modules at startup, the bot will automatically attempt to load any missing dependencies first (provided they are themselves in the default modules list) and then retry loading your module. The recovery chains across dependencies, so a default module that depends on another default module, which itself depends on a third, will all load in the correct order regardless of how they are stored.

For modules loaded manually via the [module load command](Commands#load-and-unload-modules), the bot will report the missing dependencies to the user, who must then load them by hand.

Dependencies are matched by file name without the `.py` extension — for `modules/mymod.py` you pass `"mymod"`.

<br>

### Restricting Commands by Configuration
If a command needs configuration values that the bot owner sets via the [config command](Commands#config-commands), you can gate the command with [required_config](Documentation#required_configrequirements). The decorator stops the command from running unless every named configuration key is present, sends the invoker a message listing the missing keys, and works on prefix commands, slash commands, and hybrid commands alike.

```python
import travus_bot_base as tbb
from discord import Interaction, app_commands
from discord.ext import commands

class WelcomeCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @app_commands.command(name="alert", description="Send a manual alert.")
    @tbb.required_config(["alert_channel"])
    async def alert(self, interaction: Interaction, alert: str):
        channel = interaction.guild.get_channel(int(self.bot.config["alert_channel"]))
        await channel.send(alert)
```