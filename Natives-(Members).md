[Home](Home) ▸ [Natives](Natives) ▸ **Members**

#### <a name="DC_GetMemberDisplayName">DC_GetMemberDisplayName`(guildid, memberid, dest_string[])`</a>
>* **Parameters:**
>    * `guildid`: The Guild's ID with the target user in it.
>    * `memberid`: The member's ID , to get the nick name from.
>    * `dest_string`: The string destination (array) to store the member's nick name in.
>* **Returns:**
>    * Always 1 on success, 0 on failure.

**This function returns the users changeable "NickName"** - NOT the Discord User account name.

***

#### <a name="DC_GetMemberName">DC_GetMemberName`(guildid, memberid, dest_string[])`</a>
>* **Parameters:**
>    * `guildid`: The Guild with the target user in it.
>    * `memberid`: The member's ID, to get the name from.
>    * `dest_string`: The string destination (array) to store the member's name in.
>* **Returns:**
>    * Always 1 on success, 0 on failure.

**This returns the user's Discord Account name, which the user itself cannot change!**

***

#### <a name="DC_GetMemberDiscriminator">DC_GetMemberDiscriminator`(guildid, memberid, dest_string[])`</a>
>* **Parameters:**
>    * `guildid`: The Guild with the target user in it.
>    * `memberid`: The member's ID, to get the discriminator from.
>    * `dest_string`: The string destination (array) to store the member's discriminator  in.
>* **Returns:**
>    * Always 1 on success, 0 on failure.

With member discriminator is refered to their 'Username#0001' name.

#### <a name="DC_GetMemberAvatarURL">DC_GetMemberAvatarURL`(guildid, memberid, dest_string[])`</a>
>* **Parameters:**
>    * `guildid`: The Guild with the target user in it.
>    * `memberid`: The member's ID, to get the Avatar URL from.
>    * `dest_string`: The string destination (array) to store the member's Avatar URL in.
>* **Returns:**
>    * Always 1 on success, 0 on failure.

***

#### <a name="DC_GetGuildMemberID">DC_GetGuildMemberID`(guildid, memberid, dest_string[])`</a>
>* **Parameters:**
>    * `guildid`: The Guild with the target user in it.
>    * `memberid`: The member's ID, to get the discord-side 17-18 digit id.
>    * `dest_string`: The string destination (array) to store the member's discord ID in.
>* **Returns:**
>    * Always 1 on success, 0 on failure.

***

#### <a name="DC_BanGuildMember">DC_BanGuildMember`(guildid, memberid, dest_string[])`</a>
>* **Parameters:**
>    * `guildid`: The Guild with the target user in it.
>    * `memberid`: The id of the member to ban.
>* **Returns:**
>    * Always 1 on success, 0 on failure.

   ⚠️ **Currently untested, open an issue if it's not working!**

## <b>How it works (script ids):</b>
On the programs startup, all discord servers and their users are scanned for the first time. After everything has been retrieved, each discord server has an simple (just for this programs own use) **integer ID applied.** 

This makes refering to discord guilds in natives easier.
