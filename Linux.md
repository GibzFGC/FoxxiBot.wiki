# FoxxiBot on Linux
FoxxiBot on Linux utilizes ..NET 6.0 to work. FoxxiBot itself is self-contained for easy modification & access so that users can get the most out of using the bot.

On Linux, the bot requires a little more setup than Windows but the below guide should get you on your way.

`Please note that this guide will be based on Ubuntu 21.10 & 22.04LTS and has not been tested on others but should still work where applicable`

# Setting up .NET 6.0 on Linux
First you will need to Install the .NET 6.0 SDK or the .NET 6.0 Runtime which is required to run the actual bot application under Linux.

From a Terminal > use the following command to add the .NET pathing
`wget https://packages.microsoft.com/config/ubuntu/21.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb`

From there, if you wish to install the .NET SDK (for development) -- use the same terminal to run the following
`sudo apt-get update; \
sudo apt-get install -y apt-transport-https && \
sudo apt-get update && \
sudo apt-get install -y dotnet-sdk-6.0`

if you only want to run the bot, you can install the Runtime -- use the same terminal and run the following
`sudo apt-get update; \
sudo apt-get install -y apt-transport-https && \
sudo apt-get update && \
sudo apt-get install -y aspnetcore-runtime-6.0`

That should be .NET installed on Ubuntu 21.10 / 22.04LTS, it may also work for other distros.

# Installing PHP
While FoxxiBot on Windows has a pre-packaged version (8.1.X) -- Linux users will need to install their own and set it up a little bit

The easiest method is to run this command in a terminal 
`sudo apt install php8.1-{bcmath,xml,fpm,mysql,zip,intl,ldap,gd,cli,bz2,curl,mbstring,pgsql,opcache,soap,cgi}`

# Installing SQLite
Run the following terminal command to get the required extension 
`sudo apt-get install php8.1-sqlite3`

# Configuring PHP for SQLite
Now we must add SQLite to the PHP Config. Navigate to "/etc/php/8.1/cgi" and in this folder, right click > Open in Terminal and type 
`sudo gedit php.ini`


Scroll down until you see the line
;extension = sqlite3
Remove the ; and hit "save" or Ctrl+S

# Check Localhost
If you're unsure if localhost is allowed, you can run this to make sure it's turned on 
`sudo ufw allow http`

# Downloading & Running FoxxiBot
On Linux, FoxxiBot ships in a zip archive which can be extracted and stored where you'd like. Once you've placed it where you'd like, go into the newly unzipped root folder, right click in the folder and select Open in Terminal

In the terminal window, use the following command, this will give the bot read/write permissions on the machine 
`chmod 777 ./FoxxiBot`
 
Now when you want to load up FoxxiBot, head into it's root folder and right click > Open in Terminal and type 
`./FoxxiBot`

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

