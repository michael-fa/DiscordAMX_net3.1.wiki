[Home](Home) ▸ **Natives**

⚠️  ❗ **It's important to note that these are `only` DiscordAMX's pawn natives. More are added by the [pawn librarys](https://github.com/compuphase/pawn/tree/master/include) itself!**

## [Core](Natives-(Core))
* [SetTimer](Natives-(Core)#SetTimer)
* [KillTimer](Natives-(Core)#KillTimer)
* [Loadscript](Natives-(Core)#Loadscript)
* [UnloadScript](Natives-(Core)#UnloadScript)
* [gettimestamp](Natives-(Core)#gettimestamp)
* [CallRemoteFunction](Natives-(Core)#CallRemoteFunction)

## [Global](Natives-(Global))

* [DC_SetMinLogLevel](Natives-(Global)#DC_SetMinLogLevel)
* [DC_SetActivityText](Natives-(Global)#DC_SetActivityText)

## [INIFile](Natives-(INIFile))
* [INI_Delete](Natives-(INIFile)#INI_Delete)
* [INI_Open](Natives-(INIFile)#INI_Open)
* [INI_Close](Natives-(INIFile)#INI_Close)
* [INI_Write](Natives-(INIFile)#INI_Write)
* [INI_Read](Natives-(INIFile)#INI_Read)
* [INI_WriteInt](Natives-(INIFile)#INI_WriteInt)
* [INI_ReadInt](Natives-(INIFile)#INI_ReadInt)
* [INI_WriteFloat](Natives-(INIFile)#INI_WriteFloat)
* [INI_ReadFloat](Natives-(INIFile)#INI_ReadFloat)
* [INI_KeyExists](Natives-(INIFile)#INI_KeyExists)
* [INI_DeleteKey](Natives-(INIFile)#INI_DeleteKey)
* [INI_DeleteSection](Natives-(INIFile)#INI_DeleteSection)
* [INI_Exists](Natives-(INIFile)#INI_Exists)


## [Channels](Natives-(Channels))
* [DC_SendChannelMessage](Natives-(Channels)#DC_SendChannelMessage)
* [DC_CreateChannel](Natives-(Channels)#DC_CreateChannel)
* [DC_DeleteChannel](Natives-(Channels)#DC_DeleteChannel)
* [DC_SendPrivateMessage](Natives-(Channels)#DC_SendPrivateMessage)
* [DC_SendPrivateMessageEx](Natives-(Channels)#DC_SendPrivateMessageEx)
* [DC_DeletePrivateMessage](Natives-(Channels)#DC_DeletePrivateMessage)
* [DC_SendChannelMessage](Natives-(Channels)#DC_SendChannelMessage)
* [DC_SendChannelMessageEx](Natives-(Channels)#DC_SendChannelMessageEx)
* [DC_DeleteMessage](Natives-(Channels)#DC_DeleteMessage)
* [DC_SendEmbeddedImage](Natives-(Channels)#DC_SendEmbeddedImage)
* [DC_FindChannel](Natives-(Channels)#DC_FindChannel)
* [DC_GetChannelName](Natives-(Channels)#DC_GetChannelName)
* [DC_GetChannelTopic](Natives-(Channels)#DC_GetChannelTopic)
* [DC_GetChannelMention](Natives-(Channels)#DC_GetChannelMention)
* [DC_GetChannelType](Natives-(Channels)#DC_GetChannelType)

## [Members](Natives-(Members))
* [DC_GetMemberDisplayName](Natives-(Members)#DC_GetMemberDisplayName)
* [DC_GetMemberName](Natives-(Members)#DC_GetMemberName)
* [DC_GetMemberDiscriminator](Natives-(Members)#DC_GetMemberDiscriminator)
* [DC_GetMemberID](Natives-(Members)#DC_GetMemberID)
* [DC_GetMemberAvatarURL](Natives-(Members)#DC_GetMemberAvatarURL)
* [DC_BanMember](Natives-(Members)#DC_BanMember)
* [DC_UnbanMember](Natives-(Members)#DC_UnbanMember)
* [DC_TimeoutMember](Natives-(Members)#DC_TimeoutMember)
* [DC_MemberHasRole](Natives-(Members)#DC_MemberHasRole)
* [DC_SetMemberRole](Natives-(Members)#DC_SetMemberRole)
* [DC_RevokeMemberRole](Natives-(Members)#DC_RevokeMemberRole)
* [DC_BanUser](Natives-(Members)#DC_BanUser)
* [DC_UnbanUser](Natives-(Members)#DC_UnbanUser)
* [DC_IsUserBanned](Natives-(Members)#DC_IsUserBanned)

## [DMs](Natives-(DMs))
* [DC_SendPrivateMessage](Natives-(DMs)#DC_SendPrivateMessage)
* [DC_DeleteMessage](Natives-(Channels)#DC_DeleteMessage)

## [Guilds](Natives-(Guilds))
* [DC_GetGuildName](Natives-(DMs)#DC_GetGuildName)
* [DC_GetGuildCount](Natives-(DMs)#DC_GetGuildCount)
* [DC_GetGuildMemberCount](Natives-(DMs)#DC_GetGuildMemberCount)

## [Reactions](Natives-(Reactions))
* [DC_AddReaction](Natives-(Reactions)#DC_AddReaction)
* [DC_RemoveReaction](Natives-(Reactions)#DC_RemoveReaction)
* [DC_AddPrivateReaction](Natives-(Reactions)#DC_AddPrivateReaction)
* [DC_RemovePrivateReaction](Natives-(Reactions)#DC_RemovePrivateReaction)

## Notes

Please remember that Discord allows only a slow amount of POSTs, REQUESTs. Keep the amount of Natives called each second low as to 2-3 calls only if you don't know what native is 'dangerous' if handled wrong and reaching discord web-limits!