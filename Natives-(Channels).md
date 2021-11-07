[Home](Home) ▸ [Natives](Natives) ▸ **Channels**

#### <a name="DC_SendChannelMessage">DC_SendChannelMessage`(channelid[], msg[])`</a>
>* **Parameters:**
>    * `channelid`: The channel ID to send the message to, in string format.
>    * `msg`: The message, in string format, to send in the channel.
>* **Returns:**
>    * Always 1.

***

#### <a name="DC_DeleteMessage">DC_DeleteMessage`(channelid[], messageid[], reason[])`</a>
>* **Parameters:**
>    * `channelid`: The channel ID to send the message to, in string format.
>    * `messageid`: The ID of the message that has been sent, in string format.
>* **Returns:**
>    * 1 on success, 0 on failure.