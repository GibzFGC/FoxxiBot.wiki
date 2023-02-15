# FoxxiBot on Windows
FoxxiBot was built for Windows originally, taking full advantage of .NET 6.0 and being self-contained for easy modification & access so that users can get the most out of using the bot.

# Downloading & Useful Details
On Windows, FoxxiBot ships in a zip archive which can be extracted and stored where you'd like, it's self-contained and can be moved around if needed later or even stored on a USB Flash Drive if you need it on the go.

# Prerequisite Service(s)
Firstly, make sure you have the required services you need to use FoxxiBot. You will require Twitch at the least.
- [Twitch Developer Application](https://dev.twitch.tv) & a Twitch Account for the Bot
- [Discord Developer Application](https://discord.com/developers/applications)

You can of course use both Discord & Twitch API's with the bot at the same time.

# First Time Setup
When you first start up FoxxiBot, you will be greeted by a console window asking for information. You will need information from the services you registered above to complete the process.

### Bot Name
Put in the name of your Bot, it will be used internally for stuff like the !hello command

### Twitch Client ID & Client Secret
If you plan to use Twitch, enter the Twitch Developer Application details from the developer page you created earlier. This will link your Bot to Twitch for the API.

If you don't intend to use Twitch, leave both blank to stop it from doing it's setup.

### Redirect Port
The Redirect Port is used to allow the bot to OAuth through Twitch on initial start-up. It needs to be a port that can get through any firewalls on the host system.

To make life easier, it should be the port that is used by the bot to connect after setup to the Web Panel -- the default port is 25000 if one isn't selected.

### Redirect URL
The Redirect URL is used to send data from Twitch to your Bot via your main browser. If this is to be used on a personal machine, you can use `http://localhost:8080/redirect/` for quick setup on your Twitch Developer Application page and in the Bot.

If you need to set it up on a Server, then setup will be different and it would be best to join the Discord at that point for help.

### Twitch Channel to Auto-Join
Put in the Twitch Channel you'd like to use the Bot in.

### Discord Token for Discord API & Access
If you plan to use Discord, enter the Discord Developer Application details you created earlier. This will get you setup on the Discord API. If you don't intend to use Discord, leave it blank to stop it from doing it's setup.

### Discord Prefix
This sets the symbol used to handle Discord commands. We typically recommend ! or ~. If you aren't using the Discord side of the bot, just keep this blank.

# Linking Accounts
Once you've completed the above, you will be asked to link both your Bot and Broadcast Accounts to the Bot. Make sure to login on the account specified and then copy / paste the given link in the console application window into your main browser and it will ask for permissions once done.

You will be asked to do this for both, so make sure to get the accounts right and give permissions as needed.

# You're all set up!
Congratulations, if all went well -- you'll have a working copy of FoxxiBot waiting for you to tweak it as you'd like by adding your own commands, announcements, etc.

To access the web panel in a standard installation, just open your main browser and head to `http://localhost:25000`.

# Important Information
If you have set your own IP Address in the config file, you will need run the bot with Administrator privileges on Windows and make sure any firewalls on the system allow it to access the internet.