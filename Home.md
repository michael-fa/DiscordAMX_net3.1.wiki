[Home](Home)

## Reference
* [Natives](Natives)
* [Callbacks](Callbacks)
* [Definitions](Definitions)

## User Instructions
* Download the [![Generic badge](https://img.shields.io/github/v/release/michael-fa/DiscordAMX?include_prereleases)](https://github.com/michael-fa/DiscordAMX/releases)
* Make sure you've got [NET Runtime 5.*](https://dotnet.microsoft.com/download/dotnet/5.0) installed!
* [Create a Discord Application](https://www.google.com/search?q=samp+discord+application+tutorial&client=firefox-b-d&sxsrf=AOaemvLtMmdaXfuh5JlEw3MLlA6ykYWjhA%3A1636300285402&ei=_fWHYcvKF6aE9u8P4OCYoAU&oq=samp+discord+application+tutorial&gs_lcp=Cgdnd3Mtd2l6EAMyBwgAEEcQsAMyBwgAEEcQsAMyBwgAEEcQsAMyBwgAEEcQsAMyBwgAEEcQsAMyBwgAEEcQsAMyBwgAEEcQsAMyBwgAEEcQsANKBAhBGABQ8gJY8gJgkARoAXACeACAAQCIAQCSAQCYAQCgAQHIAQjAAQE&sclient=gws-wiz&ved=0ahUKEwiLvYbKzYb0AhUmgv0HHWAwBlQQ4dUDCA0&uact=5)
* Use [the WIKI](https://github.com/michael-fa/DiscordAMX/wiki) to create your own AMX Script!
* ## :warning: (ALPHA NOTE: ONLY ONE SCRIPT SUPPORTED FOR NOW! Your own Script must be put in /Scripts/ folder AND renamed to 'main.amx')

## Notes / Warnings:

* Discord Channel, User, Role, Message or any other ID's, are usually 17-18 digits. 
<b>To be able to see the ID's inside your discord application, make sure you have [DEVELOPER MODE](https://discord.com/developers/docs/game-sdk/store) enabled! If something should be changed inside your script to "NONE", use ID "000000000000000000" as a "NULL".
* Everything is expiremental and not guaranteed to work! Things can changes completely or just slightly depending on how they work out.
* We soon will support multiple discord servers: The idea will be that the scripts will be pre-determined for each guild at their OnLoad callback. (Like DC_SetScriptGuild(guild)).. this would be dynamic still - so you can move from one to another via pmcommand or whatever.