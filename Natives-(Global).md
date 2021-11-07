[Home](Home) ▸ [Natives](Natives) ▸ **Global**

#### <a name="DC_SetToken">DC_SetToken`(token[])`</a>
>* **Parameters:**
>    * `token`: The token as string.
>* **Returns:**
>    * Always 1.

Sets the token used by DiscordAMX. Set this in main() only!

**Also, this function is needed in order for your DiscordAMX Bot to work!**

This is **your bot's token**. Please use google and look for Discord Application tutorials if you don't know what to do.

***

#### <a name="DC_SetGuild">DC_SetGuild`(guildid[])`</a>
>* **Parameters:**
>    * `guildid`: The guild's ID as string.
>* **Returns:**
>    * Always 1 on success, 0 on failure.

Its important to make sure the bot has all the right permissions and intents! 
This function is also important and must be called in main() to tell the DiscordAMX Bot what Discord Server he's working with!

**We currently only support one Discord Guild (Server)!**

***

#### <a name="DC_SetMinLogLevel">DC_SetMinLogLevel`(lvl)`</a>
>* **Parameters:**
>    * `lvl`: The level between 1 and 5! (Whatever kind of message, debug, warning, error, etc.)
>* **Returns:**
>    * Always 1.

To learn more about Log Levels, [see this article](https://dsharpplus.github.io/articles/beyond_basics/logging/default.html#log-levels)!

***

#### <a name="DC_SetActivityText">DC_SetActivityText`(text[], activity_type = DISCORD_ACTIVITY_PLAYING)`</a>
>* **Parameters:**
>    * `text`: The activity text.
>    * `activity_type`: Example defines: DISCORD_ACTIVITY_PLAYING, DISCORD_ACTIVITY_LISTENING and DISCORD_ACTIVITY_COMPETING
>* **Returns:**
>    * Always 1.

Only PLAYING, LISTENING and COMPETEING are available, but [here](https://dsharpplus.github.io/api/DSharpPlus.Entities.ActivityType.html) are more details.