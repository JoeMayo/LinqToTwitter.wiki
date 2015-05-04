#### Upload Media
Sends a status update with attached media.

##### Signature:

```c#
public async Task<Media> UploadMediaAsync(
    byte[] media, CancellationToken cancelToken = default(CancellationToken))
```

##### Parameters/Filters:

| Name | Purpose | Type | Required |
|------|---------|------|----------|
| media | Image bytes to upload | byte[] | yes |
| cancelToken | Allows you to cancel the upload | CancellationToken | no |

*Return Type:* [[Media|Media Entity]]

##### Example:

```c#
        static async Task UploadMultipleImagesAsync(TwitterContext twitterCtx)
        {
            string status = 
                "Testing multi-image tweet #Linq2Twitter £ " + 
                DateTime.Now.ToString(CultureInfo.InvariantCulture);

            var imageUploadTasks = 
                new List<Task<Media>> 
                {
                    twitterCtx.UploadMediaAsync(
                        File.ReadAllBytes(@"..\..\images\200xColor_2.png")),
                    twitterCtx.UploadMediaAsync(
                        File.ReadAllBytes(@"..\..\images\WP_000003.jpg")),
                    twitterCtx.UploadMediaAsync(
                        File.ReadAllBytes(@"..\..\images\13903749474_86bd1290de_o.jpg")),
                };

            await Task.WhenAll(imageUploadTasks);

            var mediaIds =
                (from tsk in imageUploadTasks
                 select tsk.Result.MediaID)
                .ToList();

            Status tweet = await twitterCtx.TweetAsync(status, mediaIds);

            if (tweet != null)
                Console.WriteLine("Tweet sent: " + tweet.Text);
        }
```
##### Additional Information:

[Blog Post: Uploading Multiple Images in Parallel with Async and LINQ to Twitter](http://geekswithblogs.net/WinAZ/archive/2014/10/21/uploading-multiple-images-in-parallel-with-async-and-linq-to.aspx)

*Twitter API:* [media/upload](https://dev.twitter.com/rest/reference/post/media/upload)