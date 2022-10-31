[Home](Home) ▸ [Natives](Natives) ▸ **Reactions**

#### <a name="DC_AddReaction">DC_AddReaction`(guildid, channelid[], messageid[], reaction[])`</a>
>* **Parameters:**
>    * `guildid`: The **script ID** of the guild.
>    * `channelid[]`: The channel with the message in it to react to.
>    * `message[]`: The message to react in to.
>    * `reaction[]`: The reaction id (emoji id) to add.
>* **Returns:**
>    * 1 if the reaction has been added, 0 if not.

**For the emoji/reaction-ids, use developer mode in discord to show the ids in the emoji list (right click on emoji).**

***

#### <a name="DC_AddPrivateReaction">DC_AddPrivateReaction`(channelid[], messageid[], reaction[])`</a>
>* **Parameters:**
>    * `channelid[]`: The channel with the message in it to react to.
>    * `message[]`: The message to react in to.
>    * `reaction[]`: The reaction id (emoji id) to add.
>* **Returns:**
>    * 1 if the reaction has been added, 0 if not.

⚠️ This is for DM channels only.
**For the emoji/reaction-ids, use developer mode in discord to show the ids in the emoji list (right click on emoji).**

***

#### <a name="DC_RemoveReaction">DC_RemoveReaction`(guildid, channelid[], messageid[], reaction[])`</a>
>* **Parameters:**
>    * `guildid`: The **script ID** of the guild.
>    * `channelid[]`: The channel with the message in it to delete the reaction.
>    * `message[]`: The message to delete the message from.
>    * `reaction[]`: The reaction id (emoji id) to remove.
>* **Returns:**
>    * 1 if the reaction has been added, 0 if not.

***

#### <a name="DC_RemovePrivateReaction">DC_RemovePrivateReaction`(guildid, channelid[], messageid[], reaction[])`</a>
>* **Parameters:**
>    * `channelid[]`: The channel with the message in it to delete the reaction.
>    * `message[]`: The message to delete the message from.
>    * `reaction[]`: The reaction id (emoji id) to remove.
>* **Returns:**
>    * 1 if the reaction has been added, 0 if not.

⚠️ This is for DM channels only.