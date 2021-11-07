[Home](Home) ▸ [Callbacks ](Callbacks )

* **OnInit**`()`
* **OnUnload**`()`
* **OnHeartbeat**`()`
* **OnMemberJoin**`(memberid[])`
* **OnMemberLeave**`(memberid[])`
* **OnMessage**`(channelid[], memberid[], message[])`
* **OnMessageDeleted**`(messageid[])`
* **OnCommand**`(channelid[], memberid[], command[])`
    * Commands are handled like messages in your script, DiscordAMX's hardcoded command prefix is '/'!
* **OnReactionAdded**`(emojiid[], messageid[], memberid[], channelid[])`
* **OnReactionRemoved**`(emojiid[], messageid[], memberid[], channelid[])`

## Notes
Most of the IDs from Discord Entities are used and passed as strings inside the pawn scripts!