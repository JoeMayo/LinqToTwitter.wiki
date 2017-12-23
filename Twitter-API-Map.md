#### Twitter API Map
LINQ to Twitter supports 100% of the Twitter API. This map will help you navigate LINQ to Twitter and the Twitter API.

##### Timelines

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [statuses/mentions_timeline](https://developer.twitter.com/en/docs/tweets/timelines/api-reference/get-statuses-mentions_timeline) | [[Querying the Mentions Timeline]] |
| [statuses/user_timeline](https://developer.twitter.com/en/docs/tweets/timelines/api-reference/get-statuses-user_timeline) | [[Querying the User Timeline]] |
| [statuses/home_timeline](https://developer.twitter.com/en/docs/tweets/timelines/api-reference/get-statuses-home_timeline) | [[Querying the Home Timeline]] |
| [statuses/retweets_of_me](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/get-statuses-retweets_of_me) | [[Getting Statuses Retweeted About a User]] |

##### Tweets

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [statuses/retweets/:id](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/get-statuses-retweets-id) | [[Getting the Retweets of a Status]] |
| [statuses/show/:id](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/get-statuses-show-id) | [[Querying Statuses]] |
| [statuses/lookup](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/get-statuses-lookup) | [[Getting Multiple Tweets]] |
| [statuses/destroy/:id](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/post-statuses-destroy-id) | [[Destroying Statuses]] |
| [statuses/update](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/post-statuses-update) | [[Updating Statuses]] |
| [statuses/retweet/:id](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/post-statuses-retweet-id) | [[Retweeting a Status]] |
| [statuses/oembed](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/get-statuses-oembed) | [[Getting Status oEmbed Information]] |
| [statuses/retweeters/ids](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/get-statuses-retweeters-ids) | [[Getting Retweeter IDs]] |

##### Direct Message Events

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [direct_messages/events/show](https://developer.twitter.com/en/docs/direct-messages/sending-and-receiving/api-reference/get-event) | [[Showing Direct Message Events]] |
| [direct_messages/events/list](https://developer.twitter.com/en/docs/direct-messages/sending-and-receiving/api-reference/list-events) | [[Listing Direct Message Events]] |
| [direct_messages/events/new](https://developer.twitter.com/en/docs/direct-messages/sending-and-receiving/api-reference/new-event) | [[Sending Direct Message Events ]] |

##### Favorites

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [favorites/list](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/post-favorites-create) | [[Getting a List of Favorites]] |
| [favorites/destroy](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/post-favorites-destroy) | [[Destroying a Favorite]] |
| [favorites/create](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/post-favorites-create) | [[Creating a Favorite]] |

##### Friends & Followers

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [friendships/no_retweets/ids](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/post-friendships-create) | [[Showing No Retweet IDs]] |
| [friends/ids](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/get-friends-ids) | [[Listing Friends]] |
| [followers/ids](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/get-followers-ids) | [[Listing Followers]] |
| [friendships/lookup](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/get-friendships-lookup) | [[Looking Up Friendships]] |
| [friendships/incoming](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/get-friendships-incoming) | [[Showing Incoming Requests]] |
| [friendships/outgoing](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/get-friendships-outgoing) | [[Showing Outgoing Requests]] |
| [friendships/create](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/post-friendships-create) | [[Creating a Friendship]] |
| [friendships/destroy](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/post-friendships-destroy) | [[Destroying a Friendship]] |
| [friendships/update](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/post-friendships-update) | [[Updating Friendship Settings]] |
| [friendships/show](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/get-friendships-show) | [[Showing Friendship Details]] |
| [friends/list](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/get-friends-list) | [[Showing Friends]] |
| [followers/list](https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/api-reference/get-followers-list) | [[Showing Followers]] |

##### Help

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [help/configuration](https://developer.twitter.com/en/docs/developer-utilities/configuration/api-reference/get-help-configuration) | [[Getting Configuration Information]] |
| [help/languages](https://developer.twitter.com/en/docs/developer-utilities/supported-languages/api-reference/get-help-languages) | [[Retrieving Languages]] |
| [help/privacy](https://developer.twitter.com/en/docs/developer-utilities/privacy-policy/api-reference/get-help-privacy) | [[Viewing Privacy]] |
| [help/tos](https://developer.twitter.com/en/docs/developer-utilities/terms-of-service/api-reference/get-help-tos) | [[Viewing TOS]] |
| [application/rate_limit_status](https://developer.twitter.com/en/docs/developer-utilities/rate-limit-status/api-reference/get-application-rate_limit_status) | [[Getting Rate Limits]] |

##### Lists

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [lists/list](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/get-lists-list) | [[Retrieving All Lists]] |
| [lists/statuses](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/get-lists-statuses) | [[Reading List Statuses]] |
| [lists/members/destroy](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/post-lists-members-destroy) | [[Deleting a List Member]] |
| [lists/memberships](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/get-lists-memberships) | [[Learn what Lists a User is a Member Of]] |
| [lists/subscribers](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/get-lists-subscribers) | [[Getting List Subscribers]] |
| [lists/subscribers/create](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/post-lists-subscribers-create) | [[Subscribing a User to a List]] |
| [lists/subscribers/show](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/get-lists-subscribers-show) | [[Checking if a User Subscribes to a List]] |
| [lists/subscribers/destroy](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/post-lists-subscribers-destroy) | [[Deleting a List Subscription]] |
| [lists/members/create_all](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/post-lists-members-create_all) | [[Adding Multiple Members to a List]] |
| [lists/members/show](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/get-lists-members-show) | [[Checking if a User is a List Member]] |
| [lists/members](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/get-lists-members) | [[Getting List Members]] |
| [lists/members/create](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/post-lists-members-create) | [[Adding a Member to a List]] |
| [lists/destroy](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/post-lists-destroy) | [[Deleting a List]] |
| [lists/update](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/post-lists-update) | [[Updating a List]] |
| [lists/create](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/post-lists-create) | [[Creating a List]] |
| [lists/show](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/get-lists-show) | [[Getting Info on a List]] |
| [lists/subscriptions](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/get-lists-subscriptions) | [[Learn What Lists a User Subscribes to]] |
| [lists/members/destroy_all](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/post-lists-members-destroy_all) | [[Deleting Multiple List Members]] |
| [lists/ownerships](https://developer.twitter.com/en/docs/accounts-and-users/create-manage-lists/api-reference/get-lists-ownerships) | [[Finding Owned Lists]] |

##### Media

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [media/upload](https://developer.twitter.com/en/docs/media/upload-media/api-reference) | [[Uploading Images and Video]] |
| [media/metadata/create](https://developer.twitter.com/en/docs/media/upload-media/api-reference/post-media-metadata-create) | [[Adding Alt Text]] |

##### Mutes

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [mutes/users/ids](https://developer.twitter.com/en/docs/accounts-and-users/mute-block-report-users/api-reference/get-mutes-users-ids) | [[Getting Muted IDs]] |
| [mutes/users/list](https://developer.twitter.com/en/docs/accounts-and-users/mute-block-report-users/api-reference/get-mutes-users-list) | [[Getting Muted Users]] |
| [mutes/users/create](https://developer.twitter.com/en/docs/accounts-and-users/mute-block-report-users/api-reference/post-mutes-users-create) | [[Mute a User]] |
| [mutes/users/destroy](https://developer.twitter.com/en/docs/accounts-and-users/mute-block-report-users/api-reference/post-mutes-users-destroy) | [[Unmute a User]] |

##### Places & Geo

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [geo/id/:place_id](https://dev.twitter.com/docs/api/1.1/get/geo/id/%3Aplace_id) | [GeoType.ID](https://linqtotwitter.codeplex.com/wikipage?title=Getting Details on a Place) |
| [geo/reverse_geocode/show/:id](https://dev.twitter.com/docs/api/1.1/get/geo/reverse_geocode) | [GeoType.Reverse](https://linqtotwitter.codeplex.com/wikipage?title=Performing Reverse Geocode Lookups) |
| [geo/search](https://dev.twitter.com/docs/api/1.1/get/geo/search) | [GeoType.Search](https://linqtotwitter.codeplex.com/wikipage?title=Searching for Places) |
| [geo/similar_places](https://dev.twitter.com/docs/api/1.1/get/geo/similar_places) | [GeoType.SimilarPlaces](https://linqtotwitter.codeplex.com/wikipage?title=Querying Similar Places) |

##### Saved Searches

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [saved_searches/list](https://dev.twitter.com/docs/api/1.1/get/saved_searches/list) | [SavedSearchType.Searches](https://linqtotwitter.codeplex.com/wikipage?title=Getting a List of Saved Searches) |
| [saved_searches/show/:id](https://dev.twitter.com/docs/api/1.1/get/saved_searches/show/%3Aid) | [SavedSearchType.Show](https://linqtotwitter.codeplex.com/wikipage?title=Getting Info on a Saved Search) |
| [saved_searches/create](https://dev.twitter.com/docs/api/1.1/post/saved_searches/create) | [CreateSavedSearch](https://linqtotwitter.codeplex.com/wikipage?title=Creating a Saved Search) |
| [saved_searches/destroy/:id](https://dev.twitter.com/docs/api/1.1/post/saved_searches/destroy/%3Aid) | [DestroySavedSearch](https://linqtotwitter.codeplex.com/wikipage?title=Destroying a Saved Search) |

##### Search

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [search/tweets](https://developer.twitter.com/en/docs/tweets/search/api-reference/get-search-tweets) | [[Searching Twitter]] |

##### Spam Reporting

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [users/report_spam](https://dev.twitter.com/docs/api/1.1/post/users/report_spam) | [ReportSpam](https://linqtotwitter.codeplex.com/wikipage?title=Sending a Spam Notification) |

##### Streaming

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [statuses/filter](https://dev.twitter.com/docs/api/1.1/get/statuses/filter) | [StreamingType.Filter](https://linqtotwitter.codeplex.com/wikipage?title=Getting Filtered Statuses) |
| [statuses/sample](https://dev.twitter.com/docs/api/1.1/get/statuses/sample) | [StreamingType.Sample](https://linqtotwitter.codeplex.com/wikipage?title=Getting Status Samples) |
| [statuses/firehose](https://dev.twitter.com/docs/api/1.1/get/statuses/firehose) | [StreamingType.Firehose](https://linqtotwitter.codeplex.com/wikipage?title=Getting Public Statuses) |

##### Suggested Users

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [users/suggestions/:slug](https://dev.twitter.com/docs/api/1.1/get/users/suggestions/%3Aslug) | [UserType.Category](https://linqtotwitter.codeplex.com/wikipage?title=Querying Suggested Users in a Category) |
| [users/suggestions](https://dev.twitter.com/docs/api/1.1/get/users/suggestions) | [UserType.Categories](https://linqtotwitter.codeplex.com/wikipage?title=Querying Suggested User Category) |
| [users/suggestions/:slug/members](https://dev.twitter.com/docs/api/1.1/get/users/suggestions/%3Aslug/members) | [UserType.CategoryStatus](https://linqtotwitter.codeplex.com/wikipage?title=Getting User Statuses in a Category) |

##### Trends

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [trends/place](https://developer.twitter.com/en/docs/trends/trends-for-location/api-reference/get-trends-place) | [[Getting Trend Locations]] |
| [trends/available](https://developer.twitter.com/en/docs/trends/locations-with-trending-topics/api-reference/get-trends-available) | [[Retrieving Available Trend Locations]] |
| [trends/closest](https://developer.twitter.com/en/docs/trends/locations-with-trending-topics/api-reference/get-trends-closest) | [[Getting Closest Trends]] |

##### Users

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [account/settings](https://dev.twitter.com/docs/api/1.1/get/account/settings) | [AccountType.Settings](https://linqtotwitter.codeplex.com/wikipage?title=Showing Account Settings) |
| [account/verify_credentials](https://dev.twitter.com/docs/api/1.1/get/account/verify_credentials) | [AccountType.VerifyCredentials](https://linqtotwitter.codeplex.com/wikipage?title=Verifying Credentials) |
| [account/settings](https://dev.twitter.com/docs/api/1.1/post/account/settings) | [UpdateAccountSettings](https://linqtotwitter.codeplex.com/wikipage?title=Updating Account Settings) |
| [account/update_delivery_device](https://dev.twitter.com/docs/api/1.1/post/account/update_delivery_device) | [UpdateDeliveryDevice](https://linqtotwitter.codeplex.com/wikipage?title=Updating a Delivery Device) |
| [account/update_profile](https://dev.twitter.com/docs/api/1.1/post/account/update_profile) | [UpdateAccountProfile](https://linqtotwitter.codeplex.com/wikipage?title=Updating Profile Information) |
| [account/update_profile_background_image](https://dev.twitter.com/docs/api/1.1/post/account/update_profile_background_image) | [UpdateAccountBackgroundImage](https://linqtotwitter.codeplex.com/wikipage?title=Updating a Profile Background Image) |
| [account/update_profile_colors](https://dev.twitter.com/docs/api/1.1/post/account/update_profile_colors) | [UpdateAccountColors](https://linqtotwitter.codeplex.com/wikipage?title=Updating Profile Colors) |
| [account/update_profile_image](https://dev.twitter.com/docs/api/1.1/post/account/update_profile_image) | [UpdateAccountImage](https://linqtotwitter.codeplex.com/wikipage?title=Updating a Profile Image) |
| [blocks/list](https://dev.twitter.com/docs/api/1.1/get/blocks/list) | [BlockingType.List](https://linqtotwitter.codeplex.com/wikipage?title=Listing Blocked Users) |
| [blocks/ids](https://dev.twitter.com/docs/api/1.1/get/blocks/ids) | [BlockingType.Ids](https://linqtotwitter.codeplex.com/wikipage?title=Get Blocked IDs) |
| [blocks/create](https://dev.twitter.com/docs/api/1.1/post/blocks/create) | [CreateBlock](https://linqtotwitter.codeplex.com/wikipage?title=Blocking a User) |
| [blocks/destroy](https://dev.twitter.com/docs/api/1.1/post/blocks/destroy) | [DestroyBlock](https://linqtotwitter.codeplex.com/wikipage?title=Unblocking a User) |
| [users/lookup](https://dev.twitter.com/docs/api/1.1/get/users/lookup) | [UserType.Lookup](https://linqtotwitter.codeplex.com/wikipage?title=Querying User Details) |
| [users/show](https://dev.twitter.com/docs/api/1.1/get/users/show) | [UserType.Show](https://linqtotwitter.codeplex.com/wikipage?title=Querying User Info) |
| [users/search](https://dev.twitter.com/docs/api/1.1/get/users/search) | [UserType.Search](https://linqtotwitter.codeplex.com/wikipage?title=Searching for Users) |
| [users/contributees](https://dev.twitter.com/docs/api/1.1/get/users/contributees) | [UserType.Contributees](https://linqtotwitter.codeplex.com/wikipage?title=Querying User Contributees) |
| [users/contributors](https://dev.twitter.com/docs/api/1.1/get/users/contributors) | [UserType.Contributors](https://linqtotwitter.codeplex.com/wikipage?title=Querying User Contributors) |
| [account/remove_profile_banner](https://dev.twitter.com/docs/api/1.1/post/account/remove_profile_banner) | [RemoveProfileBanner](https://linqtotwitter.codeplex.com/wikipage?title=Removing the Profile Banner) |
| [account/update_profile_banner](https://dev.twitter.com/docs/api/1.1/post/account/update_profile_banner) | [UpdateProfileBanner](https://linqtotwitter.codeplex.com/wikipage?title=Updating the Profile Banner) |
| [users/profile_banner](https://dev.twitter.com/docs/api/1.1/get/users/profile_banner) | [UserType.BannerSizes](https://linqtotwitter.codeplex.com/wikipage?title=Querying Profile Banner Sizes) |

*Twitter API:* [REST API v1.1](https://developer.twitter.com/en/docs/api-reference-index)