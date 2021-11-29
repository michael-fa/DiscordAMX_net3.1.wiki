[Home](Home) ▸ [Callbacks ](Callbacks )

* **OnInit**`()`
* **OnUnload**`()`
* **OnHeartbeat**`(ping)`
* **OnConsoleInput**`(input[])`
* **OnMemberJoin**`(guildid, memberid)`
* **OnMemberLeave**`(guildid, memberid)`
* **OnChannelMessage**`(guildid, channelid[], memberid, message[])`
* **OnChannelMessageDeleted**`(guildid, channelid[], messageid[])`
* **OnReactionAdded**`(guildid, emojiid[], messageid[], memberid, channelid[])`
* **OnReactionRemoved**`(guildid, emojiid[], messageid[], memberid, channelid[])`
* **OnPrivateReactionAdded**`(emojiid[], messageid[], memberid, channelid[])`
* **OnPrivateReactionRemoved**`(emojiid[], messageid[], memberid, channelid[])`
* **OnPrivateMessage**`(channel[], memberid[], messageid[], msg[])`
* **OnPrivateMessageDeleted**`(channelid[], memberid[], message[])`

## Notes
Most of the IDs from Discord Entities are used and passed as strings inside the pawn scripts, in their whole original 16-18 digit fashion.  
**EXCEPT: guild's and members**
They are handled as integers for simplicity's sake. Also, for all private DM actions memberid **will be passed as their original, 17-18 digit ID-string**