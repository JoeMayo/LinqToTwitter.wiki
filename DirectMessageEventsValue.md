#### DirectMessageEventsValue Entity

The direct message events value entity contains the response from twitter commands and queries associated with direct message events. The input column designates whether the property is populated by the user and not Twitter (yes) or if it is a property populated by Twitter (no).

##### Properties:

| Name | Purpose | Type | Input |
|------|---------|------|-------|
| DMEvent | Twitter DM event container for a single event. e.g. Show query or NewDirectMessageEventAsync call. | [[DMEvent]] | no |
| DMEvents | Twitter DM event container for multiple events e.g. List query | List<[[DMEvent]]> | no |
| Apps | Show and List queries populate this to show which app created the DM. You need to use JSON.NET because the nested object ID is a property matching the app id, which is different for every app, precluding the ability to assign a C# property. | JObject | no |
| NextCursor | Cursor for subsequent queries - supports paging. | string | no |

*Twitter API:* [direct_messages/events](https://developer.twitter.com/en/docs/direct-messages/sending-and-receiving/api-reference)