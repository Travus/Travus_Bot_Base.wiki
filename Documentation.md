# Documentation
This page serves as documentation for all classes and functions exposed for usage in the *[travus_bot_base.py](https://github.com/Travus/Travus_Bot_Base/blob/master/travus_bot_base.py)* file. These are intended to make module development possible and easy. Some of the classes and functions described here is required to make fully fledged modules, such as the [TravusBotBase](#class-travusbotbase) class and the [add_module](#add_modulename-author-usage-description-additional_credits-image_link) function. Meanwhile other classes and functions are intended to be used to make development easier, such as the [GlobalTextChannel](#class-globaltextchannel) class or the [parse_time](#parse_timeduration-minimum-maximum-error_on_exceeded) function. To see some of the functionality documented here used in practise, see the [wiki entry about modules](Module_Creation.md).

<br>

**Table of Contents**  
* [GlobalChannel](#class-globalchannel)
    * [convert](#await-convertctx-channel)
* [GlobalTextChannel](#class-globaltextchannel)
    * [convert](#await-convertctx-text_channel)
* [TravusBotBase](#class-travusbotbase)
    * [class variables](#db_con)
    * [get_bot_prefix](#get_bot_prefix)
    * [add_module](#add_modulename-author-usage-description-additional_credits-image_link)
    * [remove_module](#remove_modulename)
    * [add_commands](#add_commandscommand_list)
    * [remove_commands](#remove_commandscommand_list)
    * [update_command_states](#await-update_command_states)
    * [add_command_help](#add_command_helpcommand-category-restrictions-examples)
    * [remove_command_help](#remove_command_helpcommand)
* [TravusBotBase._HelpInfo](#class-travusbotbase_helpinfo)
    * [make_help_embed](#make_help_embedctx)
* [TravusBotBase._ModuleInfo](#class-travusbotbase_moduleinfo)  
    * [make_about_embed](#make_about_embedctx)

<br>

* [Standalone Functions](#standalone-functions)
    * [parse_time](#parse_timeduration-minimum-maximum-error_on_exceeded)
    * [send_in_global_channel](#await-send_in_global_channelctx-channel-msg-other_dms)
    * [db_get_one](#await-db_get_oneconnection-query-variables)
    * [db_get_all](#await-db_get_allconnection-query-variables)
    * [db_set](#await-db_setconnection-query-variables)
    * [db_set_many](#await-db_set_manyconnection-queries-variables)
    * [can_run](#await-can_runcommand-ctx)
    * [cur_time](#cur_time)
    * [del_message](#await-del_messagemsg)
    * [clean](#cleanctx-text-escape_markdown)
    * [unembed_urls](#unembed_urlstext)
    * [split_long_messages](#split_long_messagestext-max_len-delimiter)

<br> <br>

---
### *class* GlobalChannel
Converts to a [TextChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.TextChannel), [VoiceChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.VoiceChannel) or [User](https://discordpy.readthedocs.io/en/latest/api.html?#discord.User).  
This class can be used by typing command arguments, in which case the argument will automatically be converted to one of the above mentioned types. It can also be manually used via its [convert](#await-convertctx-channel) method. If the conversion fails the command will fail and return its usage to the user, if defined. This converter will convert `dm` and similar keywords into the user themselves.

The lookup strategy is as follows (in order):
1. The `dm`, `dms`, `pm` and `pms` keywords.
2. Converting to a user via [converter](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.UserConverter).
3. Converting to a text channel via [converter](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.TextChannelConverter).
4. Getting the channel with ID via [Bot.get_channel](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Bot.get_channel).

<br>

* #### *await* convert(ctx, channel)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).  
  This function does the actual conversion, it is automatically called when used as typing in command arguments, and can be called manually.

  **Parameters**
  * **ctx**([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context)) - The context the triggering command was ran with.
  * **channel**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The argument that is being converted.

  **Returns**  
  Any kind of channel, including a user which can be used as a DM channel.  
  **Type:** Union\[[TextChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.TextChannel), [VoiceChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.VoiceChannel), [User](https://discordpy.readthedocs.io/en/latest/api.html?#discord.User)]

<br> <br>

---
### *class* GlobalTextChannel
Converts to a [TextChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.TextChannel) or [User](https://discordpy.readthedocs.io/en/latest/api.html?#discord.User).  
This class can be used by typing command arguments, in which case the argument will automatically be converted to one of the above mentioned types. It can also be manually used via its [convert](#await-convertctx-text_channel) method. If the conversion fails the command will fail and return its usage to the user, if defined. This converter will convert `dm` and similar keywords into the user themselves.

The lookup strategy is as follows (in order):
1. The `dm`, `dms`, `pm` and `pms` keywords.
2. Converting to a user via [converter](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.UserConverter).
3. Converting to a text channel via [converter](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.TextChannelConverter).
4. Getting the channel with ID via [Bot.get_channel](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Bot.get_channel).

<br>

* #### *await* convert(ctx, text_channel)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).  
  This function does the actual conversion, it is automatically called when used as typing in command arguments, and can be called manually.

  **Parameters**
  * **ctx**([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context)) - The context the triggering command was ran with.
  * **text_channel**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The argument that is being converted.

  **Returns**  
  Any kind of text channel, including a user which can be used as a DM channel.  
  **Type:** Union\[[TextChannel](https://discordpy.readthedocs.io/en/latest/api.html?#discord.TextChannel), [User](https://discordpy.readthedocs.io/en/latest/api.html?#discord.User)]

<br> <br>

---
### *class* TravusBotBase
Represents a Discord bot.  
This class subclasses [discord.ext.commands.Bot](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Bot) and as a result anything that you can do with a [discord.ext.commands.Bot](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Bot) you can do with this bot. It also has some additional variables and functions as described below.

<br>

* ##### db_con
  The connection to the database the bot opens and uses. This uses the [asqlite](https://gist.github.com/Rapptz/c1ff9fc7dc15194f305eb13e6cb57de1) implementation by [Rapptz](https://github.com/Rapptz). This connection is intended to be used with some of the [standalone database functions](#await-db_get_oneconnection-query-variables) provided.  
  **Type:** [asqlite.Connection](https://gist.github.com/Rapptz/c1ff9fc7dc15194f305eb13e6cb57de1#file-asqlite-py-L227)

<br>

* ##### last_module_error
  The last error that occurred during the loading, unloading or reloading of a module. The message stored in this variable is human readable, prepending what module it originates from. If no module errors have occurred since the last restart, this this is `None`.  
  **Type:** Optional\[[str](https://docs.python.org/3/library/stdtypes.html#str)]

<br>

* ##### last_error
  The last error that occurred, formatted to include the time it occurred and the ID of the user that caused it, if applicable. These are the same messages that are written to the terminal. If no errors have occurred since the last restart, this is `None`.  
  **Type:** Optional\[[str](https://docs.python.org/3/library/stdtypes.html#str)]

<br>

* ##### extension_ctx
  This variable saves the context when a module is loaded. Once the module has finished loading, this is set back to `None`. Using this, modules can get some insight into how they are loaded, such as who loaded them, in what channel and server, and so forth.  
  **Type:** Optional\[[discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context)]

<br>

* ##### help
  This dictionary maps from command names to internal [TravusBotBase._HelpInfo](#class-travusbotbase_helpinfo) objects. This is used by the help command to send help entries. The [_HelpInfo](#class-travusbotbase_helpinfo) class is a private internal class inside the [TravusBotBase](#class-travusbotbase) class.  
  **Type:** Dict\[[str](https://docs.python.org/3/library/stdtypes.html#str), [TravusBotBase._HelpInfo](#class-travusbotbase_helpinfo)]

<br>

* ##### modules
  This dictionary maps from module names to internal [TravusBotBase._ModuleInfo](#class-travusbotbase_moduleinfo) objects. This is used by the about command to send module about entries. The [_ModuleInfo](#class-travusbotbase_moduleinfo) class is a private internal class inside the [TravusBotBase](#class-travusbotbase) class.  
  **Type:** Dict\[[str](https://docs.python.org/3/library/stdtypes.html#str), [TravusBotBase._ModuleInfo](#class-travusbotbase_moduleinfo)]

<br>

* ##### prefix
  The secondary bot prefix beside pinging the bot. Changed via the [prefix command](Commands.md#changing-prefix). If no secondary prefix is set, this is `None`. Defaults to `None`, but is overwritten with what is read from the database when the bot starts. If nothing is found in the database, it is set to `!`.  
  **Type:** Optional\[[str](https://docs.python.org/3/library/stdtypes.html#str)]

<br>

* ##### delete_messages
  Determines if the bot is set to delete command triggers. Changed via the [deletemessages command](Commands.md#deleting-command-triggers). This is `1` when command triggers are deleted, and `0` when not. Defaults to `1`, but is overwritten with what is read from the database when the bot starts. If nothing is found in the database, it is set to `1`.  
  **Type:** [int](https://docs.python.org/3/library/functions.html#int)

<br>

* ##### is_connected
  Used to track if the bot is currently connected to Discord. Set to `0` when the bot disconnects from Discord, set to `1` when the bot connects.  
  **Type:** [int](https://docs.python.org/3/library/functions.html#int)

<br>

* ##### has_started
  Used to track if the bot has performed startup actions. Required for bot not to re-run startup code when reconnecting to Discord. Defaults to `0`, set to `1` when startup tasks are completed.  
  **Type:** [int](https://docs.python.org/3/library/functions.html#int)

<br>

* #### get_bot_prefix()
  This function is used to retrieve the current secondary bot prefix if one is set. If no secondary bot prefix is set it till return a bot mention in text form, as to work in code blocks, followed by a space.
  
  **Returns**  
  Either the current secondary prefix, or a bot mention followed by a space.  
  **Type:** [str](https://docs.python.org/3/library/stdtypes.html#str)

<br>

* #### add_module(name, author, usage, description, additional_credits, image_link)
  This function registers a module's information with the bot. This is required for the [about](Commands.md#view-module--bot-information) and [usage](Commands.md#help-commands) commands to work for the module. For more info see the [wiki entry about modules](Module_Creation.md). As such this function should be called when loading a new module.
  
  **Parameters**
  * **name**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The module name. This is what the about command will use.
  * **author**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The 'Authored By' blurb in the about command. Supports `\n` and `\t`.
  * **usage**(Optional\[Callable\[\[], Union\[[str](https://docs.python.org/3/library/stdtypes.html#str), [discord.Embed](https://discordpy.readthedocs.io/en/latest/api.html?#discord.Embed)]]) - Function returning str or embed.
  * **description**(Optional\[[str](https://docs.python.org/3/library/stdtypes.html#str)]) - A description of the module. Does not support `\n` and `\t`.
  * **additional_credits**(Optional\[[str](https://docs.python.org/3/library/stdtypes.html#str)]) - The 'Additional Credits' blurb. Similar to **author**.
  * **image_link**(Optional\[[str](https://docs.python.org/3/library/stdtypes.html#str)]) - A link to an image to be shown by the about command.

<br>

* #### remove_module(name)
  This function removes module information from the bot. This function should be called when a module is unloaded from the bot.
  
  **Parameters**
  * **name**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The name of the module to be removed.

<br>

* #### add_commands(command_list)
  This function serves the same purpose of [discord.ext.commands.Bot.add_command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Bot.add_command), except it allows adding multiple commands as once. It is generally preferred to use [cogs](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?highlight=cog#discord.ext.commands.Cog) instead of loose commands and adding them via this command.
  
  **Parameters**
  * **command_list**(List\[[discord.ext.commands.Command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Command)]) - A list of commands.

<br>

* #### remove_commands(command_list)
  This function serves the same purpose of [discord.ext.commands.Bot.remove_command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Bot.remove_command), except it allows removing multiple commands as once. It is generally preferred to use [cogs](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?highlight=cog#discord.ext.commands.Cog) instead of loose commands and removing them via this command.
  
  **Parameters**
  * **command_list**(List\[Union\[[discord.ext.commands.Command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Command), [str](https://docs.python.org/3/library/stdtypes.html#str)]]) - A list of commands or names.

<br>

* #### *await* update_command_states()
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).  
  This function queries the database and updates the visibility and availability of all added commands according to what they have been set to by the [command command](Commands.md#disable--hide-commands). This is automatically ran when modules are loaded or reloaded. If commands are added outside of module loading, this command should be called to set the appropriate visibility and availability as to what was previously saved.

<br>

* #### add_command_help(command, category, restrictions, examples)
  This command registers a command help entry for a command. This is required for the command to show up in the help list, and for the help provide a message when it is used with the command name. This command should be called for every command and subcommand added when a module is loaded.
  
  **Parameters**
  * **command**([discord.ext.commands.Command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Command)) - The command for which to add the help entry.
  * **category**(Optional\[[str](https://docs.python.org/3/library/stdtypes.html#str)]) - The category in the help command list to add the command under.
  * **restrictions**(Dict\[[str](https://docs.python.org/3/library/stdtypes.html#str), Union\[[str](https://docs.python.org/3/library/stdtypes.html#str), List\[[str](https://docs.python.org/3/library/stdtypes.html#str)]]]) - The command restrictions. See below.
  * **examples**(List\[[str](https://docs.python.org/3/library/stdtypes.html#str)]) - A list of strings that, when put after the command, form working examples.
  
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
  * **command**(Union\[[discord.ext.commands.Command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Command), [str](https://docs.python.org/3/library/stdtypes.html#str), List\[Union\[[discord.ext.commands.Command](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Command), [str](https://docs.python.org/3/library/stdtypes.html#str)]], Type\[[discord.ext.commands.Cog](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?highlight=cog#discord.ext.commands.Cog)]]) - A command, command name, list of commands or command names, or a cog class.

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
This class is used to store information for a module's about entry, and is responsible for generating the embed that is sent be the [about command](Commands.md#view-module--bot-information).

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
### Standalone Functions
These functions are not part of any class. They are meant to make certain actions easier for module developers as they can handle some usual things for you. There is also a wrapper for the included [asqlite](https://gist.github.com/Rapptz/c1ff9fc7dc15194f305eb13e6cb57de1) async sqlite3 solution included, though these do not need to be used.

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
  * **minimum**(Optional\[[int](https://docs.python.org/3/library/functions.html#int)]) - The maximum amount of time in seconds. No maximum if omitted.
  * **maximum**(Optional\[[int](https://docs.python.org/3/library/functions.html#int)]) - The minimum amount of time in seconds. No minimum if omitted. 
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

* #### *await* db_get_one(connection, query, variables)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).  
  Retrieve one result from the database, using [fetchone](https://docs.python.org/3/library/sqlite3.html#sqlite3.Cursor.fetchone).
  
  **Parameters**  
  * **connection**([asqlite.Connection](https://gist.github.com/Rapptz/c1ff9fc7dc15194f305eb13e6cb57de1#file-asqlite-py-L227)) - The database connection. Should be [TravusBotBase.db_con](#db_con).
  * **query**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The database query. Should be a standard sqlite3 query.
  * **variables**(Tuple\[[Any](https://docs.python.org/3/library/typing.html#typing.Any)]) - A tuple of variables for the query.
  
  **Returns**  
  A tuple of results or None if nothing was found.  
  **Type:** Optional\[Tuple\[[Any](https://docs.python.org/3/library/typing.html#typing.Any)]]


<br>

* #### *await* db_get_all(connection, query, variables)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).  
  Retrieve all results from the database, using [fetchall](https://docs.python.org/3/library/sqlite3.html#sqlite3.Cursor.fetchall).
  
  **Parameters**  
  * **connection**([asqlite.Connection](https://gist.github.com/Rapptz/c1ff9fc7dc15194f305eb13e6cb57de1#file-asqlite-py-L227)) - The database connection. Should be [TravusBotBase.db_con](#db_con).
  * **query**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The database query. Should be a standard sqlite3 query.
  * **variables**(Tuple\[[Any](https://docs.python.org/3/library/typing.html#typing.Any)]) - A tuple of variables for the query.
  
  **Returns**  
  A list of tuples of results or None if nothing was found.  
  **Type:** Optional\[List\[Tuple\[[Any](https://docs.python.org/3/library/typing.html#typing.Any)]]]


<br>

* #### *await* db_set(connection, query, variables)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).  
  Execute a database query with [execute](https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection.execute).
  
  **Parameters**  
  * **connection**([asqlite.Connection](https://gist.github.com/Rapptz/c1ff9fc7dc15194f305eb13e6cb57de1#file-asqlite-py-L227)) - The database connection. Should be [TravusBotBase.db_con](#db_con).
  * **query**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The database query. Should be a standard sqlite3 query.
  * **variables**(Tuple\[[Any](https://docs.python.org/3/library/typing.html#typing.Any)]) - A tuple of variables for the query.
  
  **Returns**  
  If an integrity error was encountered the error is returned, otherwise `None` is returned.  
  **Type:** Optional\[[sqlite3.IntegrityError](https://docs.python.org/3/library/sqlite3.html#sqlite3.IntegrityError)]


<br>

* #### *await* db_set_many(connection, queries, variables)
  This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine).  
  Execute multiple consecutive database queries with [execute](https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection.execute). If there are less tuples of variables than queries, then the missing variable tuples are assumed to be empty. This was many variable-less queries can be run without having to include the appropriate amount of empty variable tuples.
  
  **Parameters**  
  * **connection**([asqlite.Connection](https://gist.github.com/Rapptz/c1ff9fc7dc15194f305eb13e6cb57de1#file-asqlite-py-L227)) - The database connection. Should be [TravusBotBase.db_con](#db_con).
  * **queries**(Tuple\[[str](https://docs.python.org/3/library/stdtypes.html#str)]) - A tuple of database queries. Should be a standard sqlite3 query.
  * **variables**(Tuple\[Tuple\[[Any](https://docs.python.org/3/library/typing.html#typing.Any)]) - A tuple of tuples of variables for the queries in order.
  
  **Returns**  
  If an integrity error was encountered the error is returned, otherwise `None` is returned.  
  **Type:** Optional\[[sqlite3.IntegrityError](https://docs.python.org/3/library/sqlite3.html#sqlite3.IntegrityError)]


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

* #### clean(ctx, text, escape_markdown)
  This function takes a text, and attempts to turn mentions into plain text, in order to prevent pings. Can also escape markdown.
  
  **Parameters**  
  * **ctx**([discord.ext.commands.Context](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html?#discord.ext.commands.Context)) - The context the triggering command was ran with.
  * **text**([str](https://docs.python.org/3/library/stdtypes.html#str)) - The text to clean.
  * **escape_markdown**([bool](https://docs.python.org/3/library/functions.html#bool)) - Whether to escape markdown or not. Defaults to `True`.
  
  **Returns**  
  The cleaned text.  
  **Type:** [str](https://docs.python.org/3/library/stdtypes.html#str)


<br>

* #### unembed_urls(text)
  This function takes a text, and un-embeds URLs who would otherwise embed. All URLs whose embeds are not already suppressed will be turned into URLs with surprised embeds by the usage of `<>`.
  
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
  **Type:** List[[str](https://docs.python.org/3/library/stdtypes.html#str)]
