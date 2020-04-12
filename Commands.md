# Commands
This page will list all commands and explain what they are used for. It will go over both commands from the bot base and the bundled dev module. The first section talks about how to read the syntax the bot base uses for it's commands. The next section will then go over all the commands in the bot base itself, and the last section will go over the commands in the optional dev module.

<br>

### Reading Command Usage
When a command is used incorrectly or incompletely the bot will respond with the intended usage of the command, if defined by the command creator. This is defined for all commands that ship with the bot base. This document also uses the same styling for the command usage as the included commands.

Arguments encased in angle brackets `<>` are required.  
Arguments encased in parenthesis `()` are optional and may be skipped.  
Arguments written entirely in UPPERCASE are placeholders for other values.  
Arguments **not** written entirely in UPPERCASE are exact keywords.  
When there are multiple arguments separated by a slash `/` any of them will work.

Since the usage the bot sends back when incomplete or incorrect commands are used is defined by the command creator, it cannot be guaranteed that custom commands follow this convention. It is however recommended that they do for consistency's sake, and all modules supplied as part of this repository will follow this style.

<br>

**Table of Contents**  
* [Included Commands](#included-commands)
    * [Help Commands](#help-commands)
    * [Changing Prefix](#changing-prefix)
    * [Deleting Command Triggers](#deleting-command-triggers)
    * [Extend Functionality With Modules](#extend-functionality-with-modules)
    * [Set Default Modules](#set-default-modules)
    * [Disable & Hide Commands](#disable--hide-commands)
    * [View Module & Bot Information](#view-module--bot-information)
    * [Shutting Down](#shutting-down)
* [Dev Module Commands](#dev-module-commands)
    * [Getting IDs](#getting-ids)
    * [Advanced Development Commands](#advanced-development-commands)

---
<br> <br>

## Included Commands
This section will go over the included commands. The commands are grouped by what they do. Every section starts with a basic description of the functionality, then lists commands associated with that functionality and explains what they do. The commands will show both the generalized command usage as well of examples of them being used.


<br> <br>

### Help Commands  
One of the biggest issues with making commands intended for other people to use is documenting them in a way that lets other people can use them confidently. Things that seem obvious to us as developers is usually a lot less obvious to other, specially if they are not used to using bots already. If commands are correctly set up the bot base will automatically reply with the correct syntax when a command is used with missing arguments, or arguments that fail type checks. Additionally the bot base makes it easy to integrate easy to use help information for commands.

**Command: `help`**  
**Examples: `help`**  
This is the basic help command. If it is used on it's own it will list all commands that have help information registered by the module creator. All commands that come with the bot base also have help information registered. These commands can also be categorized when the help information is registered. The list will not include any disabled or hidden commands, and will also filter out any commands the user of the help command does not have permission to use. The only exception to this is if the command can be used by the user, but only in direct messages. In this case they will still be shown in the list when used in a server, but marked as direct message only. The reverse does not apply due to channel permissions among other things.

**Command: `help <COMMAND NAME>`**  
**Examples: `help about`, `help prefix`, `help help`**  
When passing a command name alongside the help command the command's help information will be displayed. The help information includes a description of the command, a list of aliases for the command, a set of restrictions, such as required roles, and a list of examples of the command being used. The exact content depends on what the module creator has registered. When using the command with a sub-command, it will attempt to show the sub-command's help text, if unavailable, it will try to display the parent command's help text.

**Command: `usage (BOT NAME)`**  
**Examples: `usage`, `usage My Discord Bot`**  
The usage command returns a message intended to clarify how to us the bot, going over how to use the help command and how to run commands.

**Command: `usage <MODULE NAME>`**  
**Examples: `usage dev`**  
When using the command with a module name, the usage command will return a message defined by the module creator on how to use the module.

---
<br> <br>

### Changing Prefix  
*A bot prefix is something that users have to start commands with, in order for the bot to recognize it as a command.* The bot base supports both mentioning (pinging) the bot, as well as one more additional prefix which can be set by the bot owner and is changeable on-the-fly. It can also be removed at which point the bot will only respond when mentioned. The bot will display the current prefix in it's status. If the secondary prefix has been removed it will indicate only responding to mentions in it's status. The default prefix is `!`.

**Command: `prefix <NEW_PREFIX/remove>`**  
**Examples: `prefix $`, `prefix bot ?`, `prefix remove`**  
This will set the prefix to some text or symbol. The new prefix can be multiple characters long, and supports spaces inside the prefix, but not at the start or end of it. Using `remove` will remove this extra prefix, this will cause the bot to only respond when pinged. 

---
<br> <br>

### Deleting Command Triggers  
There are endless debates on if messages that triggers commands should be deleted or not. Some people prefer having their command triggers removed to reduce clutter, others would like them to stay. This bot base supports both cases, and the behaviour can be toggled on-the-fly by server administrators. Per default this is enabled.

**Command: `deletemessages <on/off>`**  
**Examples: `deletemessages on`, `deletemessages off`**  
This will turn command trigger deletion on or off. Accepted values to enable command trigger deletion are `enable`, `on`, `true`, `yes`, `y`, `+` and `1`. Accepted values to disable command trigger deletion are `disable`, `off`, `false`, `no`, `n`, `-` and `0`.

---
<br> <br>

### Extend Functionality with Modules  
One of the main features the bot base has is easy extendability. New features and commands can be added, changed or removed at any time while disrupting other functionality as little as possible. Administrators can load, unload and reload so called *modules*, which are essentially additional python files including commands, or other functionality. By doing so one doesn't need to restart the bot if one wants to add, remove or change a module. Additionally, all other modules bar the one being loaded, unloaded or reloaded will be unaffected. This way the bot can continue to function while more functions and commands are created, tested or removed. See the [wiki entry about modules](https://github.com/Travus/Travus_Bot_Base/wiki/Module_Creation) for information on making modules. All commands in this category are administrator-only.

**Command: `module list`**  
**Examples: `module list`**  
This command will show you a list of all currently loaded modules. As well as a list of all available modules the bot can find that are not already loaded.

**Command: `module load <MODULE NAME>`**  
**Examples: `module load dev`**  
This command will load a module. If the module is not found or an error is encountered while loading the module, the loading is canceled safely and the user informed.

**Command: `module unload <MODULE NAME>`**  
**Examples: `module unload dev`**  
This command will unload a module. Doing so will cause all functionality contained in or reliant on the module in question to stop functioning.

**Command: `module reload <MODULE NAME>`**  
**Examples: `module reload dev`**  
This command will unload, and then load a module. Any errors that are encountered during this will cause the reloading process to cancel safely and the user to be informed.

**Command: `module error`**  
**Examples: `module error`**  
This command will show the last error that was encountered during the loading or reloading of a module. This can be used for debugging purposes by module maintainers.

---
<br> <br>

### Set Default Modules  
Logically following after adding, removing and changing functionality with modules is having said modules start automatically with the bot in case it ever does need to be restarted. This is exactly what default modules are, modules that start alongside the bot. When loading a module fails upon startup then the loading process of that module is canceled safely, logged to the console and the error is available with the module error command.

**Command: `default list`**  
**Examples: `default list`**  
This command lets the bot owner see a list of all current default modules. A list of all modules can be found with the `module list` command.

**Command: `default add MODULE_NAME`**  
**Examples: `default add dev`**  
This command allows the bot owner to add a default module. It will not immediately load the module if it is not already loaded, but the module will automatically load upon startup going forward.

**Command: `default remove MODULE_NAME`**  
**Examples: `default remove dev`**  
This command allows the bot owner to remove a default module. It will not immediately unload the module if it is already loaded, but will stop to automatically load upon startup going forward.

---
<br> <br>

### Disable & Hide Commands  
The bot base also gives some more granular control over individual commands different modules have. In order to to do this, individual command can be disabled or hidden. *These settings are saved by cog class and command name.*

**Command: `command disable <COMMAND NAME>`**  
**Examples: `command disable eval`, `command disable sudo`**  
This command allows a server administrator to turn a command off. Disabled commands can not be used and are removed from the list of commands the help command gives. You also cannot see the help entry of disabled commands with `help <COMMAND NAME>`. Commands in the *Core* category (such as all the commands that come with the bot base, bar the included *dev module*) cannot be disabled.

**Command: `command enable <COMMAND NAME>`**  
**Examples: `command enable eval`, `command enable sudo`**  
This command allows a server administrator to turn a command on after it has been turned off. If a command is additionally hidden, as well as disabled, then enabling it will not reverse the effect of hiding it.

**Command: `command hide <COMMAND NAME>`**  
**Examples: `command hide shutdown`, `command hide prefix`**  
This command allows a server administrator to hide a command from the list of commands the help command gives. The command can still be used even though it is hidden, and the help entry can still be accessed with `help <COMMAND NAME>` if you know the command name.

**Command: `command show <COMMAND NAME>`**  
**Examples: `command show shutdown`, `command show prefix`**  
This command allows a server administrator to un-hide a command from the help command after it has been hidden. If a command is disabled in addition to being hidden, un-hiding the command will not reverse the effect of it begin disabled.

---
<br> <br>

### View Module & Bot Information  
Every bot should have some way of displaying information about itself. In fact it's a so universal feature that this is a requirement in some servers for the bot to even be considered. Additionally, since this bot base is meant to be extended with modules there is some need to supply information about modules, as well as give credit to the module authors. This is what the about command does.

**Command: `about (BOT NAME)`**  
**Examples: `about`, `about My Discord Bot`**  
Using this command on it's own or with the bot's name will display information about the bot itself. This uses information supplied when the bot was set up, the bot's profile image, and credits for the bot base. This command can be used by everyone.

**Command: `about <MODULE NAME>`**  
**Examples: `about dev`**  
Using the command with a valid module name will show information about the module based on information given by the module creator. They can include a description, an image, a credits section and a additional credits section.

---
<br> <br>

### Shutting Down  
This function is rather self-explanatory. It allows the bot owner to shut the bot off. Either right away, or with up to a 24 hour delay. There isn't a very big use-case for this, but it's a relatively basic function and was quick to implement.

**Command: `shutdown (DELAY)`**  
**Examples: `shutdown`, `shutdown 1h30m`**  
This command lets the bot owner shut the bot off. If the command is used without the delay argument it will shut the bot off immediately. Passing a delay of up to 24 hours along will delay the shutdown. The format for this is `XhXmXs` (hours, minutes, seconds) where X is a number. Once the command has been given it cannot be canceled anymore. If the command is run multiple times with different times, it will shut down when the first time runs out.

<br> <br> <br>

## Dev Module Commands
The bot base comes with the *dev* module included. The dev module has 5 commands intended for simpler development and testing of commands. The dev module can be loaded with the `module load dev` command and is not required for the bot to function.


<br><nbr>

### Getting IDs  
In order to make commands, sometimes it helps to have a overview over IDs that represent channels and roles in a server. These can then be used to refer to the role or channel they represent.

**Command: `channelids <CHANNEL/all> (OUTPUT CHANNEL/dm)`**  
**Examples: `channelids welcome bot_room`, `channelids all dm`, `channelids announcements`**  
This command lets users who can manage channels lists channel names and their corresponding IDs. This command takes two arguments. The first argument is the channel you want the ID of, alternatively the keyword `all` can be used in order to get a list of all channels and their IDs. The second argument is the channel the IDs should be posted in. This can be any text channel both the user and the bot can write in, this can even be in another server. If the keyword `dm` is used instead the bot will post the IDs in the user's direct messages. If the second argument is omitted, the IDs will be posted in the current channel.

**Command: `roleids <ROLE/all> (OUTPUT CHANNEL/dm)`**  
**Examples: `roleids admin bot_room`, `channelids all dm`, `channelids muted`**  
This command lets users who can manage roles lists role names and their corresponding IDs. This command takes two arguments. The first argument is the role you want the ID of, alternatively the keyword `all` can be used in order to get a list of all roles and their IDs. The second argument is the channel the IDs should be posted in. This can be any text channel both the user and the bot can write in, this can even be in another server. If the keyword `dm` is used instead the bot will post the IDs in the user's direct messages. If the second argument is omitted, the IDs will be posted in the current channel.

---
<br> <br>

### Advanced Development Commands  
Sometimes it can be helpful to run the command as some other user. This is typically used to check that commands function properly with different permissions during development of modules, or to help another user who struggles with the bot by running commands for them. When running a command as someone else it's their permissions that are used as if they ran the command themselves.

**Command: `sudo <USER> (CHANNEL) <COMMAND>`**  
**Examples: `sudo Travus#8888 general help`, `sudo Travus#1000 about dev`**  
This command can be used by the bot owner to run a command on behalf of someone else, and can even simulate the command being ran in a different text channel, even across servers. For more information on how to run this command, refer to the `usage dev` command with the dev module loaded.

**Command: `eval <CODE>`**  
**Examples: `eval return 3 + 5`, `eval return bot.user.name`**  
This command can be used by the bot owner to execute code. This can be used for bug fixing, and testing. For more information on how to run this command, refer to the `usage dev` command with the dev module loaded.  
> **_NOTE:_** *Use this with caution, arbitrary code execution can destroy your bot and even the machine the bot is hosted on. This command is only available to the bot owner, and this should never be changed.*

**Command: `lasterror`**  
**Examples: `lasterror`**  
This command lets administrators see what the last error the bot encountered is. This will mirror the last error message the bot printed to the console. This will include the time the error occurred, what user caused it, and what the error was if applicable.
