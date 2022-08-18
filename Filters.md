This is a separate documentation for the filters. (Because they deserve proper explanation)

# emona - Emoji in Names
Enabled like this `!filter emona true` the filter will start to remove emoji nicknames.
If the username has emojis it will try to generate an emoji-less nickname.

This filter requires `Change Nickname` permissions.
The bot will not be able to change nicknames of people that have a higher role or are owner of the guild.

# links - Links in Messages and Names
*This filter doesn't include custom status links*

The bot will try to remove links if possible.
This feature is enabled like this `!filter links true`

Please make sure the bot has `Delete Message` and `Change Nickname` permissions.
The bot will not be able to change nicknames of people that have a higher role or are owner of the guild.