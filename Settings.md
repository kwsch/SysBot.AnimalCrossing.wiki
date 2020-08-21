When `SysBot.AnimalCrossing.exe` is run for the first time, `config.json` will be created in the same folder, and look as follows:  
![Config.json](https://i.imgur.com/2KgyDuC.png)

* **AcceptingCommands**: Boolean indicating whether or not your bot will accept commands, you will most likely want to leave this on `true`.
* **Name**: The name of your bot, seperate from the username and nickname your bot has in Discord. 
* **Token**: The token of your Discord application, to request a token go to Discord's [Developer Portal](https://discord.com/developers/applications). 
  * Do no share this token with other people, as it will allow them to run their own code on your bot account.
  * Make sure to set your bot to private, so that other people can't invite it to their own servers.
* **Prefix**: Character before your message that indicates it's a command. 
  * Default is `$`.
* **RoleCustom**: Role name of the role that is required for a user to have before they can use the bot. 
  * Leaving this empty will make it so no role is required.
* **Channels**: List of channel IDs in which commands may be used. 
  * Leaving this empty causes commands to be usable in any channel.
* **Users**: List of user IDs that are allowed to use commands. 
  * Leaving this empty causes anyone to be able to use commands.
* **Sudo**: List of user IDs that are granted sudo access, allowing them to use commands in the Control Module. 
  * A list of commands can be found on the [Discord Commands](https://github.com/kwsch/SysBot.AnimalCrossing/wiki/Discord-Commands) page.
* **SkipConsoleBotCreation**: Boolean indicating whether or not your bot will try to connect to a Switch, mostly for testing purposes for features that don't require a Switch to be connected
* **Offset**: Offset, don't change.
* **WrapAllItems**: Boolean indicating whether or not all items should be wrapped
  * Default is `yes` since this makes `drop item` the first option when selecting an item in-game, making the task more generic and faster.
* **WrappingPaper**: Indicates which type of wrapping paper should be used.
* **AutoClean**: Indicates whether or not the items surrounding the player character should be picked up while idle. 
  * This may cause furniture close to the player character to be picked up when alone on the island.
* **AllowClean**: Boolean indicating whether or not `$clean` can be used to pick up items surrounding the player character.
* **IP**: The IP that should be connected to. Y
  * You can find this by going to the Homebrew Menu on your Switch and pressing Y.
* **Port**: Port the bot will try to connect to, do not change this.