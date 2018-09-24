**Note:** This endpoint is deprecated. Please use [Showing Direct Message Events](https://github.com/JoeMayo/LinqToTwitter/wiki/Showing-Direct-Message-Events) instead.

#### Showing Direct Messages

Show direct message information.

*Entity:* [[DirectMessage|DirectMessage Entity]]
*Type:* DirectMessageType.Show

##### Parameters/Filters:

| Name | Purpose | Type | Required |
|------|---------|------|----------|
| ID | Direct message ID | ulong | yes |
| FullText | Include DMs longer than 140 characters | bool | false |

##### v3.0 Example:

```c#
            var dmResponse =
                await
                    (from dm in twitterCtx.DirectMessage
                     where dm.Type == DirectMessageType.Show &&
                           dm.ID == 2078013265
                     select dm)
                    .SingleOrDefaultAsync();

            if (dmResponse != null &&
                dmResponse.Recipient != null &&
                dmResponse.Sender != null)
            {
                Console.WriteLine(
                    "From: {0}\nTo:  {1}\nMessage: {2}",
                    dmResponse.Sender.Name,
                    dmResponse.Recipient.Name,
                    dmResponse.Text);
            }
```

##### v2.1 Example:

```c#
            var directMsg =
                (from dm in twitterCtx.DirectMessage
                 where dm.Type == DirectMessageType.Show &&
                       dm.ID == 2078013265
                 select dm)
                .SingleOrDefault();

            Console.WriteLine(
                "From: {0}\nTo:  {1}\nMessage: {2}",
                directMsg.Sender.Name,
                directMsg.Recipient.Name,
                directMsg.Text);
```

*Twitter API:* [direct_messages/show](https://dev.twitter.com/docs/api/1.1/get/direct_messages/show)