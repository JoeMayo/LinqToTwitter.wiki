**Note:** This endpoint is deprecated. Please use [Deleting Direct Message Events](https://github.com/JoeMayo/LinqToTwitter/wiki/Deleting-Direct-Message-Events) instead.

#### Destroying Direct Messages

Delete a direct message.

*Requires Authentication:* Yes
*Rate Limited:* No

##### Signature:

```c#
public async Task<DirectMessage> DestroyDirectMessageAsync(
    ulong id, bool includeEntites)
```

##### Parameters/Filters:

| Name | Purpose | Type | Required |
|------|---------|------|----------|
| id | ID of direct message to delete | ulong | yes |
| includeEntities | Include Twitter entities (default: true) | bool | no |

*Return Type:* [[DirectMessage|DirectMessage Entity]]

##### v3.0 Example:

```c#
            var message = 
                await twitterCtx.DestroyDirectMessageAsync(
                    243563161037455360ul, true);

            if (message != null)
                Console.WriteLine(
                    "Recipient: {0}, Message: {1}",
                    message.RecipientScreenName,
                    message.Text);
```

##### v2.1 Example:

```c#
            var message = twitterCtx.DestroyDirectMessage("189178687374110720");

            if (message != null)
            {
                Console.WriteLine(
                    "Recipient: {0}, Message: {1}",
                    message.RecipientScreenName,
                    message.Text);
            }
```

*Twitter API:* [direct_messages/destroy](https://dev.twitter.com/docs/api/1.1/post/direct_messages/destroy)