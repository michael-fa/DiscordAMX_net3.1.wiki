[Home](Home) ▸ [Natives](Natives) ▸ **Channels**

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

#### <a name="DC_SendPrivateMessage">DC_SendPrivateMessage`(channelid[], userid[], msg[])`</a>
>* **Parameters:**
>    * `channelid`: The channel ID to send the message to, in string format.
>    * `userid[]`: The DiscordUser, **not a guild member** the message came from. (String, 16-18 digit Discord-type ID)
>    * `msg[]`: The message, in string format, to send in the channel.
>* **Returns:**
>    * Always 1.

#### <a name="DC_DeletePrivateMessage">DC_DeletePrivateMessage`(channelid[], messageid[], reason[])`</a>
>* **Parameters:**
>    * `channelid`: The channel id where the message should be deleted in.
>    * `messageid`: The ID of the message that should be deleted.
>    * `reason`: The reason for the deletion.
>* **Returns:**
>    * 1 on success, 0 on failure.

#### <a name="DC_FindChannel">DC_FindChannel`(guildid, channel[], destination[])`</a>
>* **Parameters:**
>    * `guildid`: The guild ID to work inside.
>    * `channel[]`: The name, or the string to look for.
>    * `destination[]`: If a channel with the correct `name` has been found, it's ID will be stored in the destination string. 
>* **Returns:**
>    * 1 if one has been found, 0 if no channel was found.

**This function looks for a channel by it's name.**