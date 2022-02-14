[Home](Home) ▸ [Natives](Natives) ▸ **Channels**

#### <a name="DC_CreateChannel">DC_CreateChannel`(guildid, channel_name[], channel_type = 0, parent[], topic[], nfsw = 0)`</a>
>* **Parameters:**
>    * `guildid`: The guild to create a channel in.
>    * `channel_name[]`: The name of the new channel.
>    * `channel_type`: The channel's type. See [Definitions](Definitions).
>    * `parent[]`: The parent (channel) of this channel. Leave it "0" if none.
>    * `topic[]`: The topic.
>    * `nsfw`: 1 if not safe for work, 0 if safe for work.
>* **Returns:**
>    * 1 on success, 0 if not.

***

#### <a name="DC_DeleteChannel">DC_DeleteChannel`(guildid, channelid[], reason[])`</a>
>* **Parameters:**
>    * `guildid`: The guild to delete the channel in.
>    * `channelid[]`: The id of the channel to delete, in string format.
>    * `reason[]`: The reason in string format.
>* **Returns:**
>    * 1 on success, 0 if not.

***

#### <a name="DC_SendChannelMessage">DC_SendChannelMessage`(guildid, channelid[], msg[])`</a>
>* **Parameters:**
>    * `channelid`: The channel ID to send the message to, in string format.
>    * `msg`: The message, in string format, to send in the channel.
>    * `guildid`: The guild's ID
>* **Returns:**
>    * Always 1.

***

#### <a name="DC_DeleteMessage">DC_DeleteMessage`(guildid, channelid[], messageid[], reason[])`</a>
>* **Parameters:**
>    * `guildid`: The guild's ID
>    * `channelid`: The channel ID to delete the message in, as string format.
>    * `messageid`: The ID of the message that should be deleted, as string format.
>    * `reason`: The reason for the deletion.
>* **Returns:**
>    * 1 on success, 0 on failure.

***

#### <a name="DC_FindChannel">DC_FindChannel`(guildid, channel[], destination[])`</a>
>* **Parameters:**
>    * `guildid`: The guild ID to work inside.
>    * `channel[]`: The name, or the string to look for.
>    * `destination[]`: If a channel with the correct `name` has been found, it's ID will be stored in the destination string. 
>* **Returns:**
>    * 1 if one has been found, 0 if no channel was found.

**This function looks for a channel by it's name.**