[Home](Home) ▸ [Callbacks ](Callbacks ) ▸ **Core**

* **OnInit**`()`
forward OnUnload();
forward OnHeartbeat();

forward OnMemberJoin(memberid[]);
forward OnMemberLeave(memberid[]);

forward OnMessage(channelid[], memberid[], message[]);
forward OnMessageDeleted(messageid[]);
forward OnCommand(channelid[], memberid[], command[]);
forward OnReactionAdded(emojiid[], messageid[], memberid[], channelid[]);
forward OnReactionRemoved(emojiid[], messageid[], memberid[], channelid[]);

## Notes
* `OnPlayerEnterDynamicArea` and `OnPlayerLeaveDynamicArea` are also called when the player is not spawned (example: spectating).
* `Streamer_OnItemStreamIn` and `Streamer_OnItemStreamOut` must be enabled using [`Streamer_ToggleItemCallbacks`](Natives-(Settings)#Streamer_ToggleItemCallbacks).
* `Streamer_OnPluginError` must be enabled using [`Streamer_ToggleErrorCallback`](Natives-(Settings)#Streamer_ToggleErrorCallback).