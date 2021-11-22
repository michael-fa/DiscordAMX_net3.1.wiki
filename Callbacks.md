[Home](Home) ▸ [Callbacks ](Callbacks )

* **OnInit**`()`
* **OnUnload**`()`
* **OnHeartbeat**`()`
* **OnMemberJoin**`(guildid, memberid)`
* **OnMemberLeave**`(guildid, memberid)`
* **OnMessage**`(guildid.channelid[], memberid, message[])`
* **OnMessageDeleted**`(guildid, channelid[], messageid[])`
* **OnCommand**`(guildid, channelid[], memberid, command[])`
    * Commands are handled like messages in your script, DiscordAMX's hardcoded command prefix is '/'!
* **OnReactionAdded**`(guildid, emojiid[], messageid[], memberid, channelid[])`
* **OnReactionRemoved**`(guildid, emojiid[], messageid[], memberid, channelid[])`

## Notes
Most of the IDs from Discord Entities are used and passed as strings inside the pawn scripts! 
**EXCEPT: guild's and members**
They are handled as integers for simplicity's sake.