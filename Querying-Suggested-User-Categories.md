#### Querying Suggested User Categories

Get list of categories for suggested users.

*Entity:* [[User|User Entity]]
*Type:* UserType.Categories

##### Parameters/Filters:

| Name | Purpose | Type | Required |
|------|---------|------|----------|
| Lang | Language to display | string | no |

##### v3.0 Example:

```c#
            var user =
                await
                (from tweet in twitterCtx.User
                 where tweet.Type == UserType.Categories
                 select tweet)
                .SingleOrDefaultAsync();

            if (user != null && user.Categories != null)
                user.Categories.ForEach(cat => 
                    Console.WriteLine("Category: " + cat.Name));
```

##### v2.1 Example:

```c#
            var users =
                from tweet in twitterCtx.User
                where tweet.Type == UserType.Categories
                select tweet;

            var user = users.SingleOrDefault();

            user.Categories.ForEach(
                cat => Console.WriteLine("Category: " + cat.Name));
```

*Twitter API:* [users/suggestions](https://dev.twitter.com/docs/api/1.1/get/users/suggestions)