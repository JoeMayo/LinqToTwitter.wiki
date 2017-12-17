#### Upload Media
Sends a status update with attached media. The media could be either an image or a video.

##### Signature:

```c#
// v3.x
public async Task<Media> UploadMediaAsync(
    byte[] media, CancellationToken cancelToken = default(CancellationToken))

// v4.x
public virtual async Task<Media> UploadMediaAsync(
    byte[] media, string mediaType, CancellationToken cancelToken = default(CancellationToken))
public virtual async Task<Media> UploadMediaAsync(
    byte[] media, string mediaType, IEnumerable<ulong> additionalOwners, CancellationToken cancelToken = default(CancellationToken))
```

##### Parameters/Filters:

| Name | Purpose | Type | Required |
|------|---------|------|----------|
| media | Image bytes to upload | byte[] | yes |
| mediaType | Media mime type. e.g. image/jpg, image/png, or video/mp4 | string | yes |
| additionalOwners | User IDs of other accounts allows to use returned Media IDs | IEnumerable&lt;ulong&gt; | no |
| cancelToken | Allows you to cancel the upload | CancellationToken | no |

*Return Type:* [[Media|Media Entity]]

##### Image Example:

```c#
        static async Task UploadMultipleImagesAsync(TwitterContext twitterCtx)
        {
            var additionalOwners = new List<ulong> { 3265644348, 15411837 };
            string status = 
                "Testing multi-image tweet #Linq2Twitter £ " + 
                DateTime.Now.ToString(CultureInfo.InvariantCulture);

            var imageUploadTasks = 
                new List<Task<Media>> 
                {
                    twitterCtx.UploadMediaAsync(
                        File.ReadAllBytes(@"..\..\images\200xColor_2.png"), "image/png", additionalOwners),
                    twitterCtx.UploadMediaAsync(
                        File.ReadAllBytes(@"..\..\images\WP_000003.jpg"), "image/jpg"),
                    twitterCtx.UploadMediaAsync(
                        File.ReadAllBytes(@"..\..\images\13903749474_86bd1290de_o.jpg"), "image/jpg"),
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

##### Video Example:

```c#
        static async Task UploadVideoAsync(TwitterContext twitterCtx)
        {
            var additionalOwners = new List<ulong> { 3265644348, 15411837 };
            string status =
                "Testing video upload tweet #Linq2Twitter £ " +
                DateTime.Now.ToString(CultureInfo.InvariantCulture);

            Media media = await twitterCtx.UploadMediaAsync(
                File.ReadAllBytes(@"..\..\images\LinqToTwitterDocs.mp4")
                , "video/mp4", "tweet_video");

            Status tweet = await twitterCtx.TweetAsync(status, new ulong[] { media.MediaID });

            if (tweet != null)
                Console.WriteLine("Tweet sent: " + tweet.Text);
        }
```

##### Additional Information:

[Blog Post: Uploading Multiple Images in Parallel with Async and LINQ to Twitter](http://geekswithblogs.net/WinAZ/archive/2014/10/21/uploading-multiple-images-in-parallel-with-async-and-linq-to.aspx)

*Twitter API:* [media/upload](https://dev.twitter.com/rest/reference/post/media/upload-chunked)