#### Updating a Profile Background Image

Set an image for user's profile background.

##### Signature:

```c#
public async Task<User> UpdateAccountBackgroundImageAsync(
    byte[] image, string fileName, string imageType, 
    bool tile, bool includeEntities, bool skipStatus)
public async Task<User> UpdateAccountBackgroundImageAsync(
    ulong mediaID, string fileName, string imageType, 
    bool tile, bool includeEntities, bool skipStatus)
public async Task<User> UpdateAccountBackgroundImageAsync(
    byte[] image, string fileName, string imageType, 
    bool tile, bool use, bool includeEntities, bool skipStatus)
```

##### Parameters/Filters:

| Name | Purpose | Type | Required |
|------|---------|------|----------|
| fileName | Image file name | string | no |
| image | Base64-encoded image | byte[] | yes |
| mediaID | ID of uploaded image | ulong | yes |
| imageType | Image file type | string | no |
| includeEntities | Include Twitter entities | bool | no |
| tile | Tile image | bool | no |
| skipStatus | Exclude status information | bool | no |

Note: Either _image_ or _mediaID_ are required, but not both.

*Return Type:* [[User|User Entity]]

##### v3.0 Example:

```c#
            byte[] imageBytes = File.ReadAllBytes(@"..\..\Images\200xColor_2.png");

            var user = await twitterCtx.UpdateAccountBackgroundImageAsync(
                imageBytes, "200xColor_2.png", "png", true, false, false);

            if (user != null)
                Console.WriteLine("User Image: " + user.ProfileImageUrl); 
```

##### v2.1 Example:

```c#
var user = twitterCtx.UpdateAccountBackgroundImage(@"..\..\image\200xColor_2.png",
                                                   /*tile:*/ false, /*use:*/ true);

Console.WriteLine("User Image: " + user.ProfileBackgroundImageUrl);
```

*Twitter API:* [account/update_profile_background_image](https://developer.twitter.com/en/docs/accounts-and-users/manage-account-settings/api-reference/post-account-update_profile_background_image)