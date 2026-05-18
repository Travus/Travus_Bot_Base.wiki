# Documentation
This page serves as documentation for all classes and functions exposed for usage in the *[travus_bot_base.py](https://github.com/Travus/Travus_Bot_Base/blob/main/travus_bot_base.py)* file. These are intended to make module development possible and easy. Some of the classes and functions described here is required to make fully fledged modules, such as the [TravusBotBase](#class-travusbotbase) class and the [add_module](#add_modulename-author-usage-description-additional_credits-image_link) function. Meanwhile other classes and functions are intended to be used to make development easier, such as the [GlobalTextChannel](#class-globaltextchannel) class or the [parse_time](#parse_timeduration-minimum-maximum-error_on_exceeded) function. To see some of the functionality documented here used in practise, see the [wiki entry about modules](Module-Creation).

<br>

**Table of Contents**  
* [GlobalChannel](#class-globalchannel)
    * [convert](#await-convertctx-argument)
* [GlobalTextChannel](#class-globaltextchannel)
    * [convert](#await-convertctx-argument-1)
* [TravusBotBase](#class-travusbotbase)
    * [class variables](#db)
    * [get_bot_prefix](#get_bot_prefix)
    * [send_response](#await-send_responseinteraction-content)
    * [update_status](#await-update_statustextactivity_type)
    * [add_module](#add_modulename-author-usage-description-additional_credits-image_link)
    * [remove_module](#remove_modulename)
    * [add_commands](#add_commandscommand_list)
    * [remove_commands](#remove_commandscommand_list)
    * [update_command_states](#await-update_command_states)
    * [add_command_help](#add_command_helpcommand-category-restrictions-examples)
    * [remove_command_help](#remove_command_helpcommand)
    * [check_dependencies](#check_dependenciesdependencies)
* [TravusBotBase._HelpInfo](#class-travusbotbase_helpinfo)
    * [make_help_embed](#make_help_embedctx)
* [TravusBotBase._ModuleInfo](#class-travusbotbase_moduleinfo)  
    * [make_about_embed](#make_about_embedctx)
* [Exceptions](#exceptions)
    * [ConfigError](#class-configerror)
    * [DependencyError](#class-dependencyerror)

<br>

* [Standalone Functions](#standalone-functions)
    * [required_config](#required_configrequirements)
    * [parse_time](#parse_timeduration-minimum-maximum-error_on_exceeded)
    * [send_in_global_channel](#await-send_in_global_channelctx-channel-msg-other_dms)
    * [send_long_text](#await-send_long_textctx-text)
    * [can_run](#await-can_runcommand-ctx)
    * [cur_time](#cur_time)
    * [del_message](#await-del_messagemsg)
    * [clean](#cleanctx-text-escape_markdown-replace_backticks)
    * [clean_no_ctx](#clean_no_ctxbot-guild-text-escape_markdown-replace_backticks)
    * [unembed_urls](#unembed_urlstext)
    * [split_long_messages](#split_long_messagestext-max_len-delimiter)

<br> <br>

---
### *class* GlobalChannel
Converts to a [TextChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.TextChannel), [VoiceChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.VoiceChannel), [DMChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.DMChannel) or other channel type.
This class can be used by typing command arguments, in which case the argument will automatically be converted to one of the above mentioned types. It can also be manually used via its [convert](#await-convertctx-argument) method. If the conversion fails the command will fail and return its usage to the user, if defined. This converter will convert `dm` and similar keywords into the user's DM channel.

The lookup strategy is as follows (in order):
1. The `dm`, `dms`, `pm` and `pms` keywords (returns a [DMChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.DMChannel)).
2. Converting to a user via [converter](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.UserConverter), then getting their DM channel.
3. Converting to a text channel via [converter](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.TextChannelConverter).
4. Getting the channel with ID via [Bot.get_channel](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Bot.get_channel).

<br>

* #### *await* convert(ctx, argument)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).
  This function does the actual conversion, it is automatically called when used as typing in command arguments, and can be called manually.

  **Parameters**
  * **ctx**([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context)) - The context the triggering command was ran with.
  * **argument**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The argument that is being converted.

  **Returns**
  Any kind of channel, including a DM channel.
  **Type:** Union\[[TextChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.TextChannel), [VoiceChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.VoiceChannel), [DMChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.DMChannel), ...]

<br> <br>

---
### *class* GlobalTextChannel
Converts to a [TextChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.TextChannel) or [DMChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.DMChannel).
This class can be used by typing command arguments, in which case the argument will automatically be converted to one of the above mentioned types. It can also be manually used via its [convert](#await-convertctx-argument-1) method. If the conversion fails the command will fail and return its usage to the user, if defined. This converter will convert `dm` and similar keywords into the user's DM channel.

The lookup strategy is as follows (in order):
1. The `dm`, `dms`, `pm` and `pms` keywords (returns a [DMChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.DMChannel)).
2. Converting to a user via [converter](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.UserConverter), then getting their DM channel.
3. Converting to a text channel via [converter](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.TextChannelConverter).
4. Getting the channel with ID via [Bot.get_channel](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Bot.get_channel).

<br>

* #### *await* convert(ctx, argument)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).
  This function does the actual conversion, it is automatically called when used as typing in command arguments, and can be called manually.

  **Parameters**
  * **ctx**([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context)) - The context the triggering command was ran with.
  * **argument**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The argument that is being converted.

  **Returns**
  Any kind of text channel, including a DM channel.
  **Type:** Union\[[TextChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.TextChannel), [DMChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.DMChannel), ...]

<br> <br>

---
### *class* TravusBotBase
Represents a Discord bot.  
This class subclasses [discord.ext.commands.Bot](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Bot) and as a result anything that you can do with a [discord.ext.commands.Bot](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Bot) you can do with this bot. It also has some additional variables and functions as described below.

<br>

* ##### db
  The connection pool to the PostgreSQL database the bot opens and uses. This uses [asyncpg](https://github.com/MagicStack/asyncpg). Use `async with self.bot.db.acquire() as conn:` to get a connection from the pool.
  **Type:** [asyncpg.Pool](https://magicstack.github.io/asyncpg/current/api/index.html#asyncpg.pool.Pool)

<br>

* ##### last_module_error
  The last error that occurred during the loading, unloading or reloading of a module. The message stored in this variable is human readable, prepending what module it originates from. If no module errors have occurred since the last restart, this this is `None`.
  **Type:** [str](https://docs.python.org/3/library/stdtypes.html#str) | None

<br>

* ##### last_error
  The last error that occurred, formatted to include the time it occurred and the ID of the user that caused it, if applicable. These are the same messages that are written to the terminal. If no errors have occurred since the last restart, this is `None`.
  **Type:** [str](https://docs.python.org/3/library/stdtypes.html#str) | None

<br>

* ##### extension_ctx
  This variable saves the context when a module is loaded. Once the module has finished loading, this is set back to `None`. Using this, modules can get some insight into how they are loaded, such as who loaded them, in what channel and server, and so forth.  
  **Type:** [discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context) | None

<br>

* ##### help
  This dictionary maps from command names to internal [TravusBotBase._HelpInfo](#class-travusbotbase_helpinfo) objects. This is used by the help command to send help entries. The [_HelpInfo](#class-travusbotbase_helpinfo) class is a private internal class inside the [TravusBotBase](#class-travusbotbase) class.  
  **Type:** dict\[[str](https://docs.python.org/3/library/stdtypes.html#str), [TravusBotBase._HelpInfo](#class-travusbotbase_helpinfo)]

<br>

* ##### modules
  This dictionary maps from module names to internal [TravusBotBase._ModuleInfo](#class-travusbotbase_moduleinfo) objects. This is used by the about command to send module about entries. The [_ModuleInfo](#class-travusbotbase_moduleinfo) class is a private internal class inside the [TravusBotBase](#class-travusbotbase) class.  
  **Type:** dict\[[str](https://docs.python.org/3/library/stdtypes.html#str), [TravusBotBase._ModuleInfo](#class-travusbotbase_moduleinfo)]

<br>

* ##### prefix
  The secondary bot prefix beside pinging the bot. Changed via the [prefix command](Commands#changing-prefix). If no secondary prefix is set, this is `None`. Defaults to `None`, but is overwritten with what is read from the database when the bot starts. If nothing is found in the database, it is set to `!`.
  **Type:** [str](https://docs.python.org/3/library/stdtypes.html#str) | None

<br>

* ##### delete_messages
  Determines if the bot is set to delete command triggers. Changed via the [deletemessages command](Commands#deleting-command-triggers). This is `1` when command triggers are deleted, and `0` when not. Defaults to `1`, but is overwritten with what is read from the database when the bot starts. If nothing is found in the database, it is set to `1`.
  **Type:** [int](https://docs.python.org/3/library/functions.html#int)

<br>

* ##### ephemeral
  Determines if slash command responses are sent as ephemeral messages (only visible to the invoking user). Changed via the [botconfig ephemeral command](Commands#configuring-slash-commands). Defaults to `True`, but is overwritten with what is read from the database when the bot starts. Module authors can use `bot.send_response()` to respect this setting automatically.
  **Type:** [bool](https://docs.python.org/3/library/functions.html#bool)

<br>

* ##### core_commands_mode
  Determines whether core commands are registered as slash commands, prefix commands, or both. Changed via the [botconfig core-commands command](Commands#configuring-slash-commands). Defaults to `"slash"`, but is overwritten with what is read from the database when the bot starts. Accepted values are `"slash"`, `"prefix"`, and `"both"`. The `help` command and `botconfig` group are always available regardless of this setting.
  **Type:** [str](https://docs.python.org/3/library/stdtypes.html#str)

<br>

* ##### config
  Dictionary of free-form configuration options, set and inspected by the bot owner via the [config command](Commands#config-commands). Module authors can read keys directly (e.g. `bot.config["alert_channel"]`) and can gate commands on required keys with the [required_config](#required_configrequirements) decorator.
  **Type:** dict\[[str](https://docs.python.org/3/library/stdtypes.html#str), [str](https://docs.python.org/3/library/stdtypes.html#str)]

<br>

* ##### send_long_text
  The handler used to send text that may exceed Discord's message limit. Defaults to [send_long_text](#await-send_long_textctx-text), which sends short text as a code block and uploads long text as a `.txt` file. Can be reassigned to a custom async function to change the behavior (e.g. uploading to a paste service). See the [Customization](Customization#replacing-the-long-output-handler) page for details.
  **Type:** Callable\[\[[Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context), [str](https://docs.python.org/3/library/stdtypes.html#str)], Coroutine\[Any, Any, None]]

<br>

* ##### is_connected
  Used to track if the bot is currently connected to Discord. Set to `0` when the bot disconnects from Discord, set to `1` when the bot connects.
  **Type:** [int](https://docs.python.org/3/library/functions.html#int)

<br>

* #### get_bot_prefix()
  This function is used to retrieve the current secondary bot prefix if one is set. If no secondary bot prefix is set it will return a bot mention in text form, as to work in code blocks, followed by a space.

  **Returns**
  Either the current secondary prefix, or a bot mention followed by a space.
  **Type:** [str](https://docs.python.org/3/library/stdtypes.html#str)

<br>

* #### *await* send_response(interaction, content)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).
  Sends a response to a slash command interaction, automatically respecting the [ephemeral](#ephemeral) setting. If the interaction has already been responded to, uses `followup.send` instead. Any additional keyword arguments are passed directly to the underlying send call.

  **Parameters**
  * **interaction**([discord.Interaction](https://discordpy.readthedocs.io/en/latest/api.html?#discord.Interaction)) - The interaction to respond to.
  * **content**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The message content. Defaults to an empty string.

<br>

* #### *await* update_status(text, activity_type)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).
  Updates the bot's presence/status message. If no text is given, automatically derives the status from the current [core_commands_mode](#core_commands_mode) and prefix (e.g. `/help`, `prefix: ! | /help`, or `prefix: !`). Can be overridden by passing a custom string.

  **Parameters**
  * **text**([str](https://docs.python.org/3/library/stdtypes.html#str) | None) - The status text to display. If `None`, derives the text from the current mode and prefix. Defaults to `None`.
  * **activity_type**([discord.ActivityType](https://discordpy.readthedocs.io/en/latest/api.html?#discord.ActivityType)) - The activity type for the status. Defaults to `discord.ActivityType.listening`.

<br>

* #### add_module(name, author, usage, description, additional_credits, image_link)
  This function registers a module's information with the bot. This is required for the [about](Commands#view-module--bot-information) and [usage](Commands#help-commands) commands to work for the module. For more info see the [wiki entry about modules](Module-Creation). As such this function should be called when loading a new module.
  
  **Parameters**
  * **name**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The module name. This is what the about command will use.
  * **author**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The 'Authored By' blurb in the about command. Supports `\n` and `\t`.
  * **usage**(Callable\[\[], [str](https://docs.python.org/3/library/stdtypes.html#str) | [discord.Embed](https://discordpy.readthedocs.io/en/latest/api.html?#discord.Embed)] | None) - Function returning str or embed. Optional.
  * **description**([str](https://docs.python.org/3/library/stdtypes.html#str) | None) - A description of the module. Does not support `\n` and `\t`. Optional.
  * **additional_credits**([str](https://docs.python.org/3/library/stdtypes.html#str) | None) - The 'Additional Credits' blurb. Similar to **author**. Optional.
  * **image_link**([str](https://docs.python.org/3/library/stdtypes.html#str) | [discord.Asset](https://discordpy.readthedocs.io/en/latest/api.html?#discord.Asset) | None) - A link to an image or asset to be shown by the about command. Optional.

<br>

* #### remove_module(name)
  This function removes module information from the bot. This function should be called when a module is unloaded from the bot.
  
  **Parameters**
  * **name**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The name of the module to be removed.

<br>

* #### add_commands(command_list)
  This function serves the same purpose of [discord.ext.commands.Bot.add_command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Bot.add_command), except it allows adding multiple commands as once. It is generally preferred to use [cogs](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?highlight=cog#discord.ext.commands.Cog) instead of loose commands and adding them via this command.
  
  **Parameters**
  * **command_list**(list\[[discord.ext.commands.Command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Command)]) - A list of commands.

<br>

* #### remove_commands(command_list)
  This function serves the same purpose of [discord.ext.commands.Bot.remove_command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Bot.remove_command), except it allows removing multiple commands as once. It is generally preferred to use [cogs](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?highlight=cog#discord.ext.commands.Cog) instead of loose commands and removing them via this command.
  
  **Parameters**
  * **command_list**(list\[[discord.ext.commands.Command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Command) | [str](https://docs.python.org/3/library/stdtypes.html#str)]) - A list of commands or names.

<br>

* #### *await* update_command_states()
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).  
  This function queries the database and updates the visibility and availability of all added commands according to what they have been set to by the [command command](Commands#disable--hide-commands). This is automatically ran when modules are loaded or reloaded. If commands are added outside of module loading, this command should be called to set the appropriate visibility and availability as to what was previously saved.

<br>

* #### add_command_help(command, category, restrictions, examples)
  This function registers a help entry for a prefix or slash command. This is required for the command to appear in the help list and for the help command to show details when used with the command name. This function should be called for every prefix and slash command (and subcommand) added when a module is loaded.
  
  **Parameters**
  * **command**([discord.ext.commands.Command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Command) | [discord.ext.commands.Group](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Group) | [discord.app_commands.Command](https://discordpy.readthedocs.io/en/latest/interactions/api.html?#discord.app_commands.Command) | [discord.app_commands.Group](https://discordpy.readthedocs.io/en/latest/interactions/api.html?#discord.app_commands.Group)) - The command for which to add the help entry. Accepts both prefix commands and slash commands.
  * **category**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The category in the help command list to add the command under. Defaults to `"no category"`.
  * **restrictions**(dict\[[str](https://docs.python.org/3/library/stdtypes.html#str), list\[[str](https://docs.python.org/3/library/stdtypes.html#str)] | [str](https://docs.python.org/3/library/stdtypes.html#str)] | None) - The command restrictions. See below. Optional.
  * **examples**(list\[[str](https://docs.python.org/3/library/stdtypes.html#str)] | None) - A list of strings that, when put after the command, form working examples. Optional.
  
  **Restrictions**  
  > The command help entry has its own blurb for restrictions. DM-, Server- and Owner-only restrictions are applied automatically. Further command restrictions can be defined by sending a dictionary as a command argument in this command.  
  > Command restrictions come in 3 kinds: **permission restrictions**, **role restrictions** and **other restrictions**. In order to send these restrictions to the command, the dictionary keys `perms`, `roles` and `other` are used.
  > * perms: A list of strings, every string represents a permission. Listed under 'Permissions:'.
  > * roles: A list of strings, every string represents a role. Listed under 'Any role of:'.
  > * other: A string. This can be anything, has no own header, and supports `\n` and `\t`.

<br>

* #### remove_command_help(command)
  This command removes the help entry for one or more commands. It can also remove the help entry for all commands in a [cog](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?highlight=cog#discord.ext.commands.Cog). When a command is removed, it's corresponding help entry should be removed upon removal.
  
  **Parameters**
  * **command**([discord.ext.commands.Command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Command) | [discord.app_commands.Command](https://discordpy.readthedocs.io/en/latest/interactions/api.html?#discord.app_commands.Command) | [discord.app_commands.Group](https://discordpy.readthedocs.io/en/latest/interactions/api.html?#discord.app_commands.Group) | type\[[discord.ext.commands.Cog](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?highlight=cog#discord.ext.commands.Cog)] | [str](https://docs.python.org/3/library/stdtypes.html#str) | list\[[discord.ext.commands.Command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Command) | [discord.app_commands.Command](https://discordpy.readthedocs.io/en/latest/interactions/api.html?#discord.app_commands.Command) | [discord.app_commands.Group](https://discordpy.readthedocs.io/en/latest/interactions/api.html?#discord.app_commands.Group) | [str](https://docs.python.org/3/library/stdtypes.html#str)]) - A prefix or slash command, command name, list thereof, or a cog class (removes all prefix and slash commands in the cog).

<br>

* #### check_dependencies(dependencies)
  Verifies that every named module is currently loaded. If any are not, raises a [DependencyError](#class-dependencyerror) carrying the missing names. Intended to be called from a module's `setup` function to declare that another module must be loaded first. See the [Module Creation](Module-Creation#declaring-module-dependencies) page for usage details.

  Dependencies are matched by file name without the `.py` extension. For `modules/mymod.py` you pass `"mymod"`.

  **Parameters**
  * **dependencies**(list\[[str](https://docs.python.org/3/library/stdtypes.html#str)]) - The module names this module depends on.

  **Raises**
  * [DependencyError](#class-dependencyerror) - If one or more named modules are not currently loaded.

<br> <br>

---
### *class* TravusBotBase._HelpInfo
Represents the help info for a command.  
This class is used to store information for a command's help entry, and is responsible for generating the embed that is sent be the help command.

> **NOTE:** This is a internal class, private to the [TravusBotBase](#class-travusbotbase) class. It is used by the help command, and is not intended to be created outside of the TravusBotBase. Detailed information about the contents of this internal class will not be given here, for more information check the class definition.

* #### make_help_embed(ctx)
  This function creates an [embed](https://discordpy.readthedocs.io/en/latest/api.html?#discord.Embed) based on the information in the class.  
  Returns the embed the help command sends when used with a command name.
  
  **Parameters**  
  * **ctx**([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context)) - The context the triggering command was ran with.
  
  **Returns**  
  The embed for the help entry of the command.  
  **Type:** [discord.Embed](https://discordpy.readthedocs.io/en/latest/api.html?#discord.Embed)

<br> <br>

---
### *class* TravusBotBase._ModuleInfo
Represents the about info for a module.  
This class is used to store information for a module's about entry, and is responsible for generating the embed that is sent be the [about command](Commands#view-module--bot-information).

> **NOTE:** This is a internal class, private to the [TravusBotBase](#class-travusbotbase) class. It is used by the about command, and is not intended to be created outside of the TravusBotBase. Detailed information about the contents of this internal class will not be given here, for more information check the class definition.

* #### make_about_embed(ctx)
  This function creates an [embed](https://discordpy.readthedocs.io/en/latest/api.html?#discord.Embed) based on the information in the class.  
  Returns the embed the about command sends when used with a module name.
  
  **Parameters**  
  * **ctx**([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context)) - The context the triggering command was ran with.
  
  **Returns**  
  The embed for the about entry of the module.  
  **Type:** [discord.Embed](https://discordpy.readthedocs.io/en/latest/api.html?#discord.Embed)

<br> <br>

---
### Exceptions
Custom exception classes raised by the bot framework. Both inherit from [discord.ext.commands.CommandError](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.CommandError), so prefix-command error handlers will receive them; `ConfigError` additionally inherits from [discord.app_commands.CheckFailure](https://discordpy.readthedocs.io/en/latest/interactions/api.html?#discord.app_commands.CheckFailure) so slash-command error handlers will too.

<br>

* #### *class* ConfigError
  Raised when a command gated by [required_config](#required_configrequirements) is invoked while one or more required configuration keys are missing. The user is notified automatically before this is raised, so module authors generally do not need to catch this themselves. Inherits from both [discord.ext.commands.CommandError](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.CommandError) and [discord.app_commands.CheckFailure](https://discordpy.readthedocs.io/en/latest/interactions/api.html?#discord.app_commands.CheckFailure).

<br>

* #### *class* DependencyError
  Raised by [check_dependencies](#check_dependenciesdependencies) when one or more required modules are not currently loaded. Carries the list of missing module names so callers can react appropriately. The default-module loader at startup catches this and attempts to recursively load any missing dependencies (provided they are themselves default modules) before retrying. Inherits from [discord.ext.commands.CommandError](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.CommandError).

  **Attributes**
  * **missing_dependencies**(list\[[str](https://docs.python.org/3/library/stdtypes.html#str)]) - The names of the modules that were missing.

<br> <br>

---
### Standalone Functions
These functions are not part of any class. They are meant to make certain actions easier for module developers as they can handle some usual things for you.

<br>

* #### required_config(requirements)
  Decorator factory that gates a command on one or more keys being present in [bot.config](#config). When the command is invoked and any of the listed keys are missing, the user is notified of the missing keys and a [ConfigError](#class-configerror) is raised, which prevents the command body from running. Works on prefix commands, slash commands, and hybrid commands. See the [Module Creation](Module-Creation#restricting-commands-by-configuration) page for usage details.

  **Parameters**
  * **requirements**([Iterable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Iterable)\[[str](https://docs.python.org/3/library/stdtypes.html#str)]) - The configuration keys that must be present in [bot.config](#config) for the command to run.

  **Returns**
  A decorator that registers the check on the wrapped command.


<br>

* #### parse_time(duration, minimum, maximum, error_on_exceeded)
  This function parses time from a string into the amount of seconds. The string should consist of one or more numbers followed by a time unit. Negative numbers are supported, and the same unit can be used more than once. The order does not matter.
  
  An example of a valid time string would be `1H30M-10S`. This would equate to 1 hour, 29 minutes and 50 seconds, returning 5390, the total amount of seconds.
  A upper and lower bound can be set, and you can set behaviour for when these bounds are exceeded, either to fall back to the limit, or to raise and exception.
  
  |  Unit |   Time  | Seconds |
  |:-----:|:-------:|:-------:|
  | **W** | Weeks   | 604800  |
  | **D** | Days    | 86400   |
  | **H** | Hours   | 3600    |
  | **M** | Minutes | 60      |
  | **S** | Seconds | 1       |
  
  **Parameters**  
  * **duration**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The duration to parse into seconds.
  * **minimum**([int](https://docs.python.org/3/library/functions.html#int) | None) - The minimum amount of time in seconds. No minimum if omitted.
  * **maximum**([int](https://docs.python.org/3/library/functions.html#int) | None) - The maximum amount of time in seconds. No maximum if omitted.
  * **error_on_exceeded**([bool](https://docs.python.org/3/library/functions.html#bool)) - Raise exception when exceeding limit. Defaults to `True`. 
  
  **Returns**  
  The given time in seconds. If *error_on_exceeded* is set to `False` then the maximum or minimum will be used when they are exceeded. Otherwise a exception is raised.  
  **Type:** [int](https://docs.python.org/3/library/functions.html#int)


<br>

* #### *await* send_in_global_channel(ctx, channel, msg, other_dms)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).  
  Sends a message in a [GlobalTextChannel](#class-globaltextchannel). You can toggle if sending messages to other user's direct messages is allowed or not.
  
  **Parameters**  
  * **ctx**([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context)) - The context the triggering command was ran with.
  * **channel**([GlobalTextChannel](#class-globaltextchannel)) - The channel the message should be sent to.
  * **msg**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The message to send.
  * **other_dms**([bool](https://docs.python.org/3/library/functions.html#bool)) - If sending to direct messages of other users is allowed. Defaults to `False`.


<br>

* #### *await* send_long_text(ctx, text)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).
  Sends text as a code block if it fits within Discord's message limit, otherwise uploads it as a `.txt` file. This is the default handler assigned to `bot.send_long_text`. Currently used by the `eval` command, and may be used by other commands in the future. Can be replaced with a custom implementation (e.g. a paste service) by reassigning `bot.send_long_text` — see the [Customization](Customization#replacing-the-long-output-handler) page.

  **Parameters**
  * **ctx**([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context)) - The context the triggering command was ran with.
  * **text**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The text to send.


<br>

* #### *await* can_run(command, ctx)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).  
  This command checks if a command can be run in a certain context without raising an exception. This can be used to determine if a user can run a command in a certain channel.
  
  **Parameters**  
  * **command**([discord.ext.commands.Command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Command)) - The command to check.
  * **ctx**([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context)) - The context to test the command with.
  
  **Returns**  
  Whether the command can be successfully run with the supplied context.  
  **Type:** [bool](https://docs.python.org/3/library/functions.html#bool)


<br>

* #### cur_time()
  Returns the current time in the following format: `YYYY-MM-DD hh:mm`. Time is in UTC.
  
  **Returns**  
  The time in the following format: `YYYY-MM-DD hh:mm`.  
  **Type:** [str](https://docs.python.org/3/library/stdtypes.html#str)


<br>

* #### *await* del_message(msg)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).  
  This function attempts to delete a message, handling and logging permissions errors to console.
  
  **Parameters**  
  * **msg**([discord.Message](https://discordpy.readthedocs.io/en/latest/api.html?#discord.Message)) - The message to delete.


<br>

* #### clean(ctx, text, escape_markdown, replace_backticks)
  This function takes a text, and attempts to turn mentions into plain text, in order to prevent pings. Can also escape markdown.

  **Parameters**
  * **ctx**([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context)) - The context the triggering command was ran with.
  * **text**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The text to clean.
  * **escape_markdown**([bool](https://docs.python.org/3/library/functions.html#bool)) - Whether to escape markdown or not. Defaults to `True`.
  * **replace_backticks**([bool](https://docs.python.org/3/library/functions.html#bool)) - Whether to replace backtick characters with a lookalike to prevent code block breakage. Defaults to `False`.

  **Returns**
  The cleaned text.
  **Type:** [str](https://docs.python.org/3/library/stdtypes.html#str)


<br>

* #### clean_no_ctx(bot, guild, text, escape_markdown, replace_backticks)
  This function takes a text, and attempts to turn mentions into plain text, in order to prevent pings. Works identically to [clean](#cleanctx-text-escape_markdown-replace_backticks) but does not require a command context — useful in slash command handlers where no `ctx` object is available.

  **Parameters**
  * **bot**([TravusBotBase](#class-travusbotbase)) - The bot instance.
  * **guild**([discord.Guild](https://discordpy.readthedocs.io/en/latest/api.html?#discord.Guild) | None) - The guild the command was used in, or `None` for DMs.
  * **text**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The text to clean.
  * **escape_markdown**([bool](https://docs.python.org/3/library/functions.html#bool)) - Whether to escape markdown or not. Defaults to `True`.
  * **replace_backticks**([bool](https://docs.python.org/3/library/functions.html#bool)) - Whether to replace backtick characters with a lookalike to prevent code block breakage. Defaults to `False`.

  **Returns**
  The cleaned text.
  **Type:** [str](https://docs.python.org/3/library/stdtypes.html#str)


<br>

* #### unembed_urls(text)
  This function takes a text, and un-embeds URLs that would otherwise embed. All URLs whose embeds are not already suppressed will be turned into URLs with suppressed embeds by the usage of `<>`.
  
  **Parameters**  
  * **text**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The text in which to un-embed URLs.
  
  **Returns**  
  The un-embeded text.  
  **Type:** [str](https://docs.python.org/3/library/stdtypes.html#str)


<br>

* #### split_long_messages(text, max_len, delimiter)
  This function takes a text, a max length, and a delimiter. Splits the text at delimiters into the least amount of parts in such a way that no part of it is longer than the max length if possible. The delimiter is not removed in the process. This function is intended to be used to split messages that are too long for Discord to be split into multiple smaller ones.
  
  **Parameters**  
  * **text**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The text to split into parts.
  * **max_len**([int](https://docs.python.org/3/library/functions.html#int)) - The maximum length of the individual parts. Defaults to `1950`.
  * **delimiter**([str](https://docs.python.org/3/library/stdtypes.html#str)) - A single character on which the text can be split. Defaults to `' '` (space).
  
  **Returns**  
  The text split into parts of max length.  
  **Type:** list\[[str](https://docs.python.org/3/library/stdtypes.html#str)]
