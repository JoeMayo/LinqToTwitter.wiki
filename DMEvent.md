#### DMEvent Entity

The DMEvent entity contains response details from twitter commands and queries associated with direct message events. The input column designates whether the property is populated by the user and not Twitter (yes) or if it is a property populated by Twitter (no).

##### Properties:

| Name | Purpose | Type | Input |
|------|---------|------|-------|
| CreatedAt | Helper property for C# DateTime matching CreatedTimestamp (so you don't have to convert it yourself). | DateTime | no |
| ID | DM ID | string | no |
| MessageCreate | Twitter container for message and metadata. | [[MessageCreate]] | no |
| Type | Type of event: message_create for new DMs. | string | no |

*Twitter API:* [direct_messages/events](https://developer.twitter.com/en/docs/direct-messages/sending-and-receiving/api-reference)