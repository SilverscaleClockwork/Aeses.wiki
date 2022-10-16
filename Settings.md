# Settings
The bot has a lot of settings that you can change, and there are still some in development.

## Enviroment Variables
The enviroment variables are the easiest way to change some settings for the bot without changing anything in the files, they are even accessable for containers which makes them the main way to configure the bot.

If you do not know how to create Enviroment Variables or cannot edit those in your current system, creating a `.env` file would be the best option.
In an `.env` file the variables are written like that.
`NAME_OF_VARIABLE=VALUE`

### Variables that are available:
The defaults are in most cases optimized for the main instance of the bot.

- `DISCORD_TOKEN` important to give the bot an account to use.
- `PREFIX` change the default message prefix of the bot (message prefixes will be deprecated at some point.)
- `ACTIVITY_OVERWRITE` this sets a text that will be used instead of the default activities.
- `DATABASE_ENGINE` database engine in sqlalchemy notation.
- `DATABASE_URL` the full database url, including user and password. By default the bot saves the data in `./data.db`
- `DEBUG` everything will be temporary, except messages

## Dialogs
The dialogs will slowly move to `config.yml` if possible, this makes it possible to slightly change the output of a command.

## Avatar
The bot will automatically use the `default-profile.png`, but It won't overwrite already existing Avatar. It's perfectly possible to select a profile picture in the developer webpanel of discord and the bot will keep it.

## Emotes
### Emote Texts
The texts for emotes can be changed in the `config.yml` file. 

The makros `{myself}` and `{target}` are used for this. `{myself}` is the user that typed the command and `{target}` is the user that was given as optional parameter. Because the parameters change in that way it's important that those emotes have both `with_target` and `alone` text settings.

### Emote Images
The Images are made possible via web links to `.gif` files as long they are available in the internet you can use every image file you want, but gifs are able to be animated.

Simply change the links in `emote-links.yml` or add some new ones, to make your collection unique.