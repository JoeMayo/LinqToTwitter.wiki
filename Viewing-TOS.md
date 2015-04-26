#### Viewing TOS 

Displays the Twitter terms of service.

*Entity:* [[Help|Help Entity]]
*Type:* HelpType.Tos

##### Parameters/Filters:

None

##### v3.0 Example:

```c#
            var helpResult =
                await
                (from test in twitterCtx.Help
                 where test.Type == HelpType.Tos
                 select test)
                .SingleOrDefaultAsync();

            if (helpResult != null)
                Console.WriteLine(helpResult.Policies);
```

*Twitter API:* [help/tos](https://dev.twitter.com/docs/api/1.1/get/help/tos)