When starting up FoxxiBot for the first time, you'll be taken through an initial setup that generates a file named config.json. This file is the heart of how the bot loads and interacts with both it's environment and the service(s) you're using (Twitch, Discord).

When you manually edit it, you will see options that are specific to use-cases that you may face -- below these extra settings will be outlined.

# Debug (Default: false)
The debug option is for use when you feel the bot isn't working correctly, it will give out more detail about what it's doing, loading and paths it's using at that time.

If you report a bug in the Issues area here or in the Discord, you may be asked to activate Debug mode by setting it to true.

# WebserverSLL (Default: false)
The web server by default is set to not use SSL or HTTPS as most will use it from their own PC or Network and not require it but for use on a Server, you may have SSL Certification and want to use it. Setting this to true will make the bot load it's server and the web panel in HTTPS mode.

This is for use where the bot is the main install on that Server / VM. It should NOT be used where an existing website is running and instead ran alongside for example Apache with a ReverseProxy to SSL it.

# ForceHTTPS (Default: false)
ForceHTTPS is for when your bot is on a Server running alongside another HTTP Server (such as Apache) and the domain being used is using SSL Certification.

If set to true, it will force the bot to use HTTPS for the web panel as long as the pathing is set up properly in a ReverseProxy or HTACCESS situation.

# BotLang (Default: English)
BotLang is used to set the language you will see the Web Panel in. Right now it only supports English and German so we're looking for help with translating it to other languages!