# Customization

For additional customization of features that come with the bot base, the code can be edited. I will not go very in-depth on this, as it is expected you know what you are doing if you are going to do so. Some simple examples of this I image are going to be wanted are listed below.

<br>

### Changing Requirements for Existing Commands  
Are you unhappy with the existing requirements? Do you want to restrict module loading to bot owner only? Do you want to let server administrators set default modules and prefix? Use manage server or a role instead of administrator for some commands? Let everyone see the module list? Well, you can do any of these things, and much more!

Simply go to the [core commands file](https://github.com/Travus/Travus_Bot_Base/blob/master/core_commands.py) and locate the command in question. Above the command you will find decorators that set the requirements, such as `@commands.is_owner()`. Here you can simply add, remove or change the requirements by using [Discord.py checks](https://discordpy.readthedocs.io/en/latest/ext/commands/api.html#checks). If the command has subcommands, make sure you make sure the checks are also replaced for the subcommands.

<br>

### Set Custom Status Message
Do you want to set a custom status message instead of it's prefix? You can do that if you want.

This needs to be changed near the end of the `on_ready` section in the main file ([link](https://github.com/Travus/Travus_Bot_Base/blob/2b74c022d6b7553005b17b0efa14ea9a9663d1cc/main.py#L195)). How to set the status is described in the [Discord.py documentation](https://discordpy.readthedocs.io/en/latest/faq.html#how-do-i-set-the-playing-status). Secondly you need to remove the line that changes the status when the prefix is changed in the prefix command in the core_commands file ([link](https://github.com/Travus/Travus_Bot_Base/blob/2b74c022d6b7553005b17b0efa14ea9a9663d1cc/core_commands.py#L101)).

