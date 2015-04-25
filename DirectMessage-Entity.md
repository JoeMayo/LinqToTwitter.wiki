#### DirectMessage Entity

The direct message entity contains properties about direct messages. The input column designates whether the property is populated by the user and not Twitter (yes) or if it is a property populated by Twitter (no).

##### Properties:

| Name | Purpose | Type | Input |
|------|---------|------|-------|
| Count | Number of items to return | int | yes |
| CreatedAt | Date when direct message was created | DateTime | no |
| ID | Direct message ID | ulong | yes |
| IDResponse | Direct message ID returned by Twitter | ulong | no |
| IDString | Direct message ID as a string | string | no |
| MaxID | Max ID to return | ulong | yes |
| Page | Page number to return | int | yes |
| Recipient | Recipient user details | [[User|User Entity]] | no |
| RecipientID | User ID of recipient | ulong | no |
| RecipientScreenName | ScreenName of recipient | string | no |
| Sender | Sender user details | [[User|User Entity]] | no |
| SenderScreenName | ScreenName of sender | string | no |
| SinceID | Return messages since this ID | ulong | yes |
| Text | Direct message text | string | yes |

*Twitter API:* not documented