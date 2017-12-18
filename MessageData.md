#### MessageData Entity

The MessageData entity contains response details from twitter commands and queries associated with direct message events. The input column designates whether the property is populated by the user and not Twitter (yes) or if it is a property populated by Twitter (no).

##### Properties:

| Name | Purpose | Type | Input |
|------|---------|------|-------|
| Text | DM Contents. | string | no |
| Entities | Extracted entities and indices in Text where they occur. | Entities | no |

*Twitter API:* [direct_messages/events](https://developer.twitter.com/en/docs/direct-messages/sending-and-receiving/api-reference)