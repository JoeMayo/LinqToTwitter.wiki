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
        public async Task<Media> UploadMediaAsync(
            byte[] media, CancellationToken cancelToken = default(CancellationToken))
        {
            if (media == null || media.Length == 0)
                throw new ArgumentNullException("image", "You must provide a byte[] of image data.");

            string updateUrl = UploadUrl + "media/upload.json";
            string imageType = "application/octet-stream";
            string name = "media";
            string randomUnusedFileName = new Random().Next(100, 999).ToString();

            var reqProc = new StatusRequestProcessor<Status>();

            RawResult =
                await TwitterExecutor.PostMediaAsync(
                    updateUrl,
                    new Dictionary<string, string>(),
                    media,
                    name,
                    randomUnusedFileName,
                    imageType,
                    cancelToken)
                    .ConfigureAwait(false);

            Status status = reqProc.ProcessActionResult(RawResult, StatusAction.MediaUpload);
            return status.Media;
        }
```
##### Additional Information:

[Blog Post: Uploading Multiple Images in Parallel with Async and LINQ to Twitter](http://geekswithblogs.net/WinAZ/archive/2014/10/21/uploading-multiple-images-in-parallel-with-async-and-linq-to.aspx)

*Twitter API:* [media/upload](https://dev.twitter.com/rest/reference/post/media/upload)