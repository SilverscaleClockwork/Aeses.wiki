`<>` are required and `[]` are optional parameters.

This list doesn't include the prefix that is set with the `PREFIX` enviroment variable, it's advised to use slash commands as much as possible. I am moving away from message commands, so it would be best to get used to it as soon as possible.
Commands that don't support the slash command system are therefore deprecated and will be erased.

The default optional parameter names are `member`, `user`, `boolean`, `reason`, `tags`. The `tags` should be given space ` ` or comma seperated `,`. The `member` optional is used in commands that normally only work in guilds, with a few exceptions.

# Automation
This module is still work in progress, but there are some features that are already working.
- `log`: A setting that changes logging channels. (This will move to settings in later releases)
- `reminder <note> <seconds>`: This command sends a note to your future self.


# Utility
- `help [command]`: shows a help page that includes either all commands or detailed info about one command.
- `info`: shows information about the bot.
- `avatar [user]`: shows the avatar image of a user.
- `whois [member]`: shows available info about a member.


# Settings
- `filter [filter_type] [boolean]`: with this command you can manage filters.


# Moderation
This commands do not warn the member that is affected.
- `!kick <member> <reason>`: this a command that is made for kicking members. (only available with `!` prefix)
- `!ban <member> <reason>`: this command is made for banning members. (only available with `!` prefix)
- `!nsfw [boolean]`: toggles the not safe for work flag of a channel. (only available with `!` prefix)
- `!slowdown <seconds>`: is there for fast editing of the slowdown settings.

# Fun
- `pokemon [pokemon name]`: shows info about random or specific pokemon.
- `booru [tags]`: this command displays a random safebooru post.


# Emotes
All emote commands have the same syntax so i will just give one example and list the available ones up.

Usage Example: `hug [member]`

Available ones are:
- `hug`
- `cry`
- `smug`
- `smile`
- `pat`
- `blush`
- `highfive`
- `kiss`
- `nom`
- `stare`
- `wave`
- `slap`