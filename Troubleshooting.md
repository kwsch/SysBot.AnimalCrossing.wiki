## Information  
This is a basic guide for common issues that users have with Sysbot.AnimalCrossing.

**I do not have CFW.**  
You are out of luck unless you are able to hack your Switch and install CFW. The rest of this guide will not be helpful to you until you solve this problem.

**I do not have Animal Crossing: New Horizons, or I do not have the game open.**  
Please ensure that you have the game and opened it.

**I am not on the latest commit.**  
Many issues people have are already fixed on more recent builds. The most recent release is not the same as the most recent commit! 
* To update to the latest commit, either clone the repo and build the solution or use [this visual guide](https://imgur.com/a/RW4hvQV) to download the latest commit prebuilt.

**I am using sys-botbase version 1.4 or 1.5.**  
Revert to [sys-botbase version 1.3](https://github.com/olliz0r/sys-botbase/releases/tag/v1.3). Version 1.4 and 1.5 are known to cause many issues.

**I am unable to connect.**  
**I instantly get a crash every time I try to connect or start a bot.**  
There is a problem with your connection details. Ensure that you have installed sys-botbase correctly (this includes putting the files in the right place and restarting your Switch), that your IP is correct (check Homebrew Menu and press Y), that your port is 6000 (DO NOT CHANGE THIS), that your PC is on the same network as your Switch, and that you are online in-game.

**I am scared of getting banned if I go online.**  
We have not heard of anyone being banned for using either of these tools. However, use these tools at your own risk, and remember to not pirate, install NSPs, etc while online.

**I have changed (some setting) but it is not working.**  
Close the bot and restart it.

**I am getting error messages such as "The server responded with error 403: Forbidden".**  
Your bot is lacking permissions it needs to properly operate. You need to either set its permissions or re-invite your bot with the correct permissions. Review the [Discord Integration](https://github.com/kwsch/SysBot.AnimalCrossing/wiki/Discord-Integration) page.

**The logs say my bot connected successfully, but the bot is not moving at all ingame.**  
Dock your joycons and disconnect any extra controllers. Check the Controller menu from Home screen and ensure that you see a [Pro Controller at the bottom](https://cdn.discordapp.com/attachments/681314564230610985/687475601510236178/unknown.png). If you see something like "No other controllers are connected," restart your Switch and re-install sys-botbase.

**I am using a hotspot/hotel Wi-Fi/Windows 7 and the bot quits working midway through a routine.**  
Use a reliable connection. Windows 7 is known to have issues.

## I have read all of this, but nothing is working.  
Make sure you have read the wiki thoroughly. Also make sure you have rebooted your Switch.  
If these still don't resolve your issue, come to the ALM Discord linked on the repository.
* Ask any Sysbot.AnimalCrossing questions in #sysbot-acnh-help.