[Home](Home) ▸ [Callbacks ](Callbacks )

* **OnInit**`()`
    * This is considered as the main entry point for all scripts. However, the *main.amx* will **always** be the first one called on startup, via the **main()** entrypoint, which will only be called for the main script! 
* **OnUnload**`()`
* **OnHeartbeat**`(ping)`
* **OnConsoleInput**`(input[])`
* **OnMemberJoin**`(guildid, memberid)`
* **OnMemberLeave**`(guildid, memberid)`
* **OnChannelMessage**`(guildid, channelid[], memberid, message[])`
* **OnChannelMessageDeleted**`(guildid, channelid[], messageid[])`
* **OnReactionAdded**`(guildid, emojiid[], messageid[], memberid, channelid[])`
* **OnReactionRemoved**`(guildid, emojiid[], messageid[], memberid, channelid[])`
* **OnPrivateReactionAdded**`(emojiid[], messageid[], memberid[], channelid[])`
* **OnPrivateReactionRemoved**`(emojiid[], messageid[], memberid[], channelid[])`
* **OnPrivateMessage**`(channel[], memberid[], messageid[], msg[])`
* **OnPrivateMessageDeleted**`(channelid[], memberid[], message[])`
* **OnGuildAdded**`(guildid, guildid_long[])`
     * The original Discord (16-18 digit long ID) is passed as **guildid_long**. The guildid integer is the script-side ID. 
* **OnGuildRemoved**`(guildid, guildid_long[])`

## Notes
Most of the IDs from Discord Entities are used and passed as strings inside the pawn scripts, in their whole original 16-18 digit fashion.  
**EXCEPT: guild's and members**
They are handled as integers for simplicity's sake. Also, for all private DM actions memberid **will be passed as their original, 17-18 digit ID-string**