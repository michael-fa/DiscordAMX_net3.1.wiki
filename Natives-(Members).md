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

#### <a name="DC_BanMember">DC_BanMember`(guildid, memberid, delete_messages_days = 0, reason[])`</a>
>* **Parameters:**
>    * `guildid`: The Guild with the target user in it.
>    * `memberid`: The id of the member to ban.
>    * `delete_messages_days`: The amount of days worth of messages from this user to be deleted.
>    * `reason[]`: The ban reason.
>* **Returns:**
>    * Always 1 on success, 0 on failure.
   ⚠️ **Currently untested, open an issue if it's not working!**

***

#### <a name="DC_UnbanMember">DC_UnbanMember`(guildid, memberid)`</a>
>* **Parameters:**
>    * `guildid`: The Guild with the target user in it.
>    * `memberid`: The id of the member to unban.
>* **Returns:**
>    * Always 1 on success, 0 on failure.
   ⚠️ **Currently untested, open an issue if it's not working!**

***
 
#### <a name="DC_TimeoutMember">DC_TimeoutMember`(guildid, memberid)`</a>
>* **Parameters:**
>    * `guildid`: The Guild with the target user in it.
>    * `memberid`: The id of the member to timeout.
>    * `seconds`: The amount of seconds for the player to be timed out.
>    * `reason[]`: The reason for the timeout.
>* **Returns:**
>    * Always 1 on success, 0 on failure.
   ⚠️ **Currently untested, open an issue if it's not working!**

***

#### <a name="DC_MemberHasRole">DC_MemberHasRole`(guildid, memberid, role_name[])`</a>
>* **Parameters:**
>    * `guildid`: The Guild with the target user in it.
>    * `memberid`: The id of the member to perform the role check.
>    * `role_name`: The name of the role
>* **Returns:**
>    * When used, this checks if the user has `role_name` as a granted discord role and return true. False if not granted.

***

#### <a name="DC_SetMemberRole">DC_SetMemberRole`(guildid, memberid, role_name[])`</a>
>* **Parameters:**
>    * `guildid`: The Guild with the target user in it.
>    * `memberid`: The id of the member to give an role.
>    * `role_name`: The name of the role to give.
>* **Returns:**
>    * Returns true if successfully granted a user role permissions. And false if any errors occurred.

***

#### <a name="DC_RevokeMemberRole">DC_RevokeMemberRole`(guildid, memberid, role_name[])`</a>
>* **Parameters:**
>    * `guildid`: The Guild with the target user in it.
>    * `memberid`: The id of the member to revoke the role.
>    * `role_name`: The name of the role to revoke.
>* **Returns:**
>    * Returns true if successfully **revoked** users role permissions. And false if any errors occurred.

***

#### <a name="DC_BanUser">DC_BanUser`(userid)`</a>
>* **Parameters:**
>    * `userid`: The id of the user to ban.
>* **Returns:**
>    * This function bans a user from any bot interaction globally (returning true if succeeded). Works about 90% - Open an [Issue](https://github.com/michael-fa/DiscordAMX/issues) if you found a bug.
>    ℹ️ Bans are stored in the programs main directory in a file called bans.txt

***

#### <a name="DC_UnbanUser">DC_UnbanUser`(userid)`</a>
>* **Parameters:**
>    * `userid`: The id of the user to unban.
>* **Returns:**
>    * This function unbans the user from all interaction with bot bot, globally. Returns true if succeeded.
>    ℹ️ Bans are stored in the programs main directory in a file called bans.txt

***
#### <a name="DC_IsUserBanned">DC_IsUserBanned`(userid)`</a>
>* **Parameters:**
>    * `userid`: The id of the user to check for.
>* **Returns:**
>    * Returns true if banned, false if not.
>    ℹ️ Bans are stored in the programs main directory in a file called bans.txt



******

## <b>How it works (script-side ids):</b>
On the bot's startup, all discord servers and their users are scanned for the first time. After everything has been retrieved, each discord server has an simple (just for this programs own use) **integer ID applied.** 

This makes refering to discord guilds in natives easier.
