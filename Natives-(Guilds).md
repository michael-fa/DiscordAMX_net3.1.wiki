[Home](Home) ▸ [Natives](Natives) ▸ **Gulds**

#### <a name="DC_GetGuildName">DC_GetGuildName`(guildid, destination[])`</a>
>* **Parameters:**
>    * `guildid`: The **script ID** of the guild to get a name from.
>    * `destination[]`: Where to store the name in.
>* **Returns:**
>    * 1 if a name could be retrieved. 0 if not.

**This function simply returns a guilds name.**

***

#### <a name="DC_GetGuildCount">DC_GetGuildCount`()`</a>
>* **Parameters:**
     None.
>* **Returns:**
>    * Returns the number of guilds available.

***

#### <a name="KillTimer">DC_GetMemberCount`(guildid)`</a>
>* **Parameters:**
>    * `guildid`: The **script id** of the guild to count the members from.
>* **Returns:**
>    * The number of members inside the guild.


## <b>Notes:</b>

* DiscordMembers (from the guild the script is conntect to) are handled with ID's. This is experimental as everything for now.
 This technique also applies to guilds.