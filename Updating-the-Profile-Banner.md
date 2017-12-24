#### Updating the Profile Banner

Update the user's profile banner.

##### Signature:

```c#
public async Task<User> UpdateProfileBannerAsync(
    byte[] banner, string fileName, string imageType)
public async Task<User> UpdateProfileBannerAsync(
    byte[] banner, string fileName, string imageType, 
    int width, int height, int offsetLeft, int offsetTop)
```

##### Parameters/Filters:

| Name | Purpose | Type | Required |
|------|---------|------|----------|
| banner | Banner image bytes | byte[] | yes |
| fileName | Name of banner to send to twitter | string | yes |
| fileType | Type of file. (e.g. png or jpg) | string | yes |
| width | Width of banner | int | no |
| height | Height of banner | int | no |
| offsetLeft | Pixels from left to begin cropping image | int | no |
| offsetTop | Pixels from top to begin cropping image | int | no |

*Return Type:* [[User|User Entity]]

##### v3.0 Example:

```c#
            byte[] fileBytes = File.ReadAllBytes(@"..\..\images\WP_000003.jpg");

            var user = 
                await twitterCtx.UpdateProfileBannerAsync(
                    fileBytes, "WP_000003.jpg", "jpg", 1252, 626, 0, 0);

            if (user != null)
                Console.WriteLine("User Image: " + user.ProfileBannerUrl); 
```

##### v2.1 Example:

```c#
            byte[] fileBytes = Utilities.GetFileBytes(@"..\..\images\WP_000003.jpg");
            var user = twitterCtx.UpdateProfileBanner(fileBytes, "WP_000003.jpg", "jpg", 1252, 626, 0, 0);

            Console.WriteLine("User Image: " + user.ProfileBannerUrl);
```

*Twitter API:* [account/update_profile_banner](https://developer.twitter.com/en/docs/accounts-and-users/manage-account-settings/api-reference/post-account-update_profile_banner)