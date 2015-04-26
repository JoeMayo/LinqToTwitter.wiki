#### Viewing Privacy

Displays the Twitter privacy policy.

*Entity:* [[Help|Help Entity]]
*Type:* HelpType.Privacy

##### Parameters/Filters:

None

##### v3.0 Example:

```c#
            var helpResult =
                await
                (from test in twitterCtx.Help
                 where test.Type == HelpType.Privacy
                 select test)
                .SingleOrDefaultAsync();

            if (helpResult != null)
                Console.WriteLine(helpResult.Policies);
```

*Twitter API:* [help/privacy](https://dev.twitter.com/docs/api/1.1/get/help/privacy)