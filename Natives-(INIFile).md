[Home](Home) ▸ [Natives](Natives) ▸ **INIFile**

#### <a name="INI_Open">`INI_Open`(file path[])`</a>
>* **Parameters:**
>    * `filepath`: The path to the file.. must be inside '/scriptfiles/'!
>* **Returns:**
>    * The fileid on success, -1 on error.

***

#### <a name="INI_Close">INI_Close`(fileid)`</a>
>* **Parameters:**
>    * `fileid`: The fileid that has been opened previously.
>* **Returns:**
>    * 1 on success, 0 on failure.

#### <a name="INI_Write">INI_Write`(fileid, key[], section[], data[])`</a>
>* **Parameters:**
>    * `channelid`: The channel ID to send the message to, in string format.
>    * `userid[]`: The DiscordUser, **not a guild member** the message came from. (String, 16-18 digit Discord-type ID)
>    * `msg`: The message, in string format, to send in the channel.
>* **Returns:**
>    * Always 1.