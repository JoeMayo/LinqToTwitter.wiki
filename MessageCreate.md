#### MessageCreate Entity

The MessageCreate entity contains response details from twitter commands and queries associated with direct message events. The input column designates whether the property is populated by the user and not Twitter (yes) or if it is a property populated by Twitter (no).

##### Properties:

| Name | Purpose | Type | Input |
|------|---------|------|-------|
| MessageData | DM Contents. | [[MessageData]] | no |
| SenderID | ID of person who sent the DM - populated for DM Show and List queries. | string | no |
| SourceAppID | ID of the application creating the DM. | string | no |
| Target | Who the DM is sent to. | [[Target]]  | no |

*Twitter API:* [direct_messages/events](https://developer.twitter.com/en/docs/direct-messages/sending-and-receiving/api-reference)