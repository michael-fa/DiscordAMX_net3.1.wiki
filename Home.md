[Home](Home)

## Reference
* [Console-Commands](Console-Commands)
* [Natives](Natives)
* [Callbacks](Callbacks)
* [Definitions](Definitions)

## User Instructions
* Download the [![Generic badge](https://img.shields.io/github/v/release/michael-fa/DiscordAMX?include_prereleases)](https://github.com/michael-fa/DiscordAMX/releases)
* Make sure you've got [NET Runtime 5.*](https://dotnet.microsoft.com/download/dotnet/5.0) AND Visual C++ 2015-2019 installed (or all of them!)!
* [Create a Discord Application](https://www.google.com/search?q=samp+discord+application+tutorial&client=firefox-b-d&sxsrf=AOaemvLtMmdaXfuh5JlEw3MLlA6ykYWjhA%3A1636300285402&ei=_fWHYcvKF6aE9u8P4OCYoAU&oq=samp+discord+application+tutorial&gs_lcp=Cgdnd3Mtd2l6EAMyBwgAEEcQsAMyBwgAEEcQsAMyBwgAEEcQsAMyBwgAEEcQsAMyBwgAEEcQsAMyBwgAEEcQsAMyBwgAEEcQsAMyBwgAEEcQsANKBAhBGABQ8gJY8gJgkARoAXACeACAAQCIAQCSAQCYAQCgAQHIAQjAAQE&sclient=gws-wiz&ved=0ahUKEwiLvYbKzYb0AhUmgv0HHWAwBlQQ4dUDCA0&uact=5)
* Paste your application bot token inside the file called `bot.token` in the main directory of discordamx!
* Use [the WIKI](https://github.com/michael-fa/DiscordAMX/wiki) to create your own pawn script!

## Notes / Warnings:

* Discord Channel, User, Role, Message or any other ID's, are usually 17-18 digits. Please keep in mind- there is ID handling for **GUILD** members (not users via DM) and guild's, making scripting somewhat easier.
<b>To be able to see the ID's inside your discord application, make sure you have [DEVELOPER MODE](https://discord.com/developers/docs/game-sdk/store) enabled! If something should be changed inside your script to "NONE", use ID "000000000000000000" as a "NULL".
* Everything is expiremental and not guaranteed to work! Things can change completely or just slightly depending on how they work out.
* Member ID's and other (scriptside) ID's start at 1 not 0!  0 = INVALID_USER 