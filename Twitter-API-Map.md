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
| [statuses/retweets/:id](https://dev.twitter.com/docs/api/1.1/get/statuses/retweets/%3Aid) | [StatusType.Retweets](https://linqtotwitter.codeplex.com/wikipage?title=Getting the Retweets of a Status) |
| [statuses/show/:id](https://dev.twitter.com/docs/api/1.1/get/statuses/show/%3Aid) | [StatusType.Show](https://linqtotwitter.codeplex.com/wikipage?title=Querying Statuses) |
| [statuses/lookup](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/get-statuses-lookup) | [[Getting Multiple Tweets]] |
| [statuses/destroy/:id](https://dev.twitter.com/docs/api/1.1/post/statuses/destroy/%3Aid) | [DestroyStatus](https://linqtotwitter.codeplex.com/wikipage?title=Destroying Statuses) |
| [statuses/update](https://dev.twitter.com/docs/api/1.1/post/statuses/update) | [UpdateStatus](https://linqtotwitter.codeplex.com/wikipage?title=Updating Statuses) |
| [statuses/retweet/:id](https://dev.twitter.com/docs/api/1.1/post/statuses/retweet/%3Aid) | [Retweet](https://linqtotwitter.codeplex.com/wikipage?title=Retweeting a Status) |
| [statuses/oembed](https://dev.twitter.com/docs/api/1.1/post/statuses/oembed) | [TweetWithOembed](https://linqtotwitter.codeplex.com/wikipage?title=Getting Status oEmbed Information) |
| [statuses/retweeters/ids](https://dev.twitter.com/docs/api/1.1/get/statuses/retweeters/ids) | [StatusType.Retweeters](https://linqtotwitter.codeplex.com/wikipage?title=Getting Retweeter IDs) |

##### Search

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [search/tweets](https://dev.twitter.com/docs/api/1.1/get/statuses/mentions_timeline) | [SearchType.Search](https://linqtotwitter.codeplex.com/wikipage?title=Searching Twitter) |

##### Streaming

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [statuses/filter](https://dev.twitter.com/docs/api/1.1/get/statuses/filter) | [StreamingType.Filter](https://linqtotwitter.codeplex.com/wikipage?title=Getting Filtered Statuses) |
| [statuses/sample](https://dev.twitter.com/docs/api/1.1/get/statuses/sample) | [StreamingType.Sample](https://linqtotwitter.codeplex.com/wikipage?title=Getting Status Samples) |
| [statuses/firehose](https://dev.twitter.com/docs/api/1.1/get/statuses/firehose) | [StreamingType.Firehose](https://linqtotwitter.codeplex.com/wikipage?title=Getting Public Statuses) |
| [user](https://dev.twitter.com/docs/api/1.1/get/user) | [StreamingType.User](https://linqtotwitter.codeplex.com/wikipage?title=Stream User Messages) |
| [site](https://dev.twitter.com/docs/api/1.1/get/site) | [StreamingType.Site](https://linqtotwitter.codeplex.com/wikipage?title=Stream Multiple User Messages) |

##### Direct Messages

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [direct_messages](https://dev.twitter.com/docs/api/1.1/get/direct_messages) | [DirectMessageType.SentTo](https://linqtotwitter.codeplex.com/wikipage?title=Querying Direct Messages Sent to a User) |
| [direct_messages/sent](https://dev.twitter.com/docs/api/1.1/get/direct_messages/sent) | [DirectMessageType.SentBy](https://linqtotwitter.codeplex.com/wikipage?title=Querying Direct Message Sent by a User) |
| [direct_messages/show](https://dev.twitter.com/docs/api/1.1/get/direct_messages/show) | [DirectMessageType.Show](https://linqtotwitter.codeplex.com/wikipage?title=Showing Direct Messages) |
| [direct_messages/destroy](https://dev.twitter.com/docs/api/1.1/post/direct_messages/destroy) | [DestroyDirectMessage](https://linqtotwitter.codeplex.com/wikipage?title=Destroying Direct Messages) |
| [direct_messages/new](https://dev.twitter.com/docs/api/1.1/post/direct_messages/new) | [NewDirectMessage](https://linqtotwitter.codeplex.com/wikipage?title=Sending Direct Messages) |


##### Direct Message Events

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [direct_messages/events/show](https://developer.twitter.com/en/docs/direct-messages/sending-and-receiving/api-reference/get-event) | [[Showing Direct Message Events]] |
| [direct_messages/events/list](https://developer.twitter.com/en/docs/direct-messages/sending-and-receiving/api-reference/list-events) | [[Listing Direct Message Events]] |
| [direct_messages/events/new](https://developer.twitter.com/en/docs/direct-messages/sending-and-receiving/api-reference/new-event) | [[Sending Direct Message Events ]] |

##### Friends & Followers

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [friendships/no_retweets/ids](https://dev.twitter.com/docs/api/1.1/get/friendships/no_retweets/ids) | [FriendshipType.NoRetweetIDs](https://linqtotwitter.codeplex.com/wikipage?title=Showing No Retweet IDs) |
| [friends/ids](https://dev.twitter.com/docs/api/1.1/get/friends/ids) | [FriendshipType.FriendIDs](https://linqtotwitter.codeplex.com/wikipage?title=Listing Friends) |
| [followers/ids](https://dev.twitter.com/docs/api/1.1/get/followers/ids) | [FriendshipType.FollowerIDs](https://linqtotwitter.codeplex.com/wikipage?title=Listing Followers) |
| [friendships/lookup](https://dev.twitter.com/docs/api/1.1/get/friendships/lookup) | [FriendshipType.Lookup](https://linqtotwitter.codeplex.com/wikipage?title=Looking Up Friendships) |
| [friendships/incoming](https://dev.twitter.com/docs/api/1.1/get/friendships/incoming) | [FriendshipType.Incoming](https://linqtotwitter.codeplex.com/wikipage?title=Showing Incoming Requests) |
| [friendships/outgoing](https://dev.twitter.com/docs/api/1.1/get/friendships/outgoing) | [FriendshipType.Outgoing](https://linqtotwitter.codeplex.com/wikipage?title=Showing Outgoing Requests) |
| [friendships/create](https://dev.twitter.com/docs/api/1.1/post/friendships/create) | [CreateFriendship](https://linqtotwitter.codeplex.com/wikipage?title=Creating a Friendship) |
| [friendships/destroy](https://dev.twitter.com/docs/api/1.1/post/friendships/destroy) | [DestroyFriendship](https://linqtotwitter.codeplex.com/wikipage?title=Destroying a Friendship) |
| [friendships/update](https://dev.twitter.com/docs/api/1.1/post/friendships/update) | [UpdateFriendshipSettings](https://linqtotwitter.codeplex.com/wikipage?title=Updating Friendship Settings) |
| [friendships/show](https://dev.twitter.com/docs/api/1.1/get/friendships/show) | [FriendshipType.Show](https://linqtotwitter.codeplex.com/wikipage?title=Showing Friendship Details) |
| [friends/list](https://dev.twitter.com/docs/api/1.1/get/friends/list) | [FriendshipType.FriendsList](https://linqtotwitter.codeplex.com/wikipage?title=Showing Friends) |
| [followers/list](https://dev.twitter.com/docs/api/1.1/get/followers/list) | [FriendshipType.FollowersList](https://linqtotwitter.codeplex.com/wikipage?title=Showing Followers) |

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

##### Suggested Users

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [users/suggestions/:slug](https://dev.twitter.com/docs/api/1.1/get/users/suggestions/%3Aslug) | [UserType.Category](https://linqtotwitter.codeplex.com/wikipage?title=Querying Suggested Users in a Category) |
| [users/suggestions](https://dev.twitter.com/docs/api/1.1/get/users/suggestions) | [UserType.Categories](https://linqtotwitter.codeplex.com/wikipage?title=Querying Suggested User Category) |
| [users/suggestions/:slug/members](https://dev.twitter.com/docs/api/1.1/get/users/suggestions/%3Aslug/members) | [UserType.CategoryStatus](https://linqtotwitter.codeplex.com/wikipage?title=Getting User Statuses in a Category) |

##### Favorites

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [favorites/list](https://dev.twitter.com/docs/api/1.1/get/favorites/list) | [FavoritesType.Favorites](https://linqtotwitter.codeplex.com/wikipage?title=Getting a List of Favorites) |
| [favorites/destroy](https://dev.twitter.com/docs/api/1.1/post/favorites/destroy) | [DestroyFavorite](https://linqtotwitter.codeplex.com/wikipage?title=Destroying a Favorite) |
| [favorites/create](https://dev.twitter.com/docs/api/1.1/post/favorites/create) | [CreateFavorite](https://linqtotwitter.codeplex.com/wikipage?title=Creating a Favorite) |

##### Lists

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [lists/list](https://dev.twitter.com/docs/api/1.1/get/lists/list) | [ListType.Lists](https://linqtotwitter.codeplex.com/wikipage?title=Getting a List of Favorites) |
| [lists/statuses](https://dev.twitter.com/docs/api/1.1/get/lists/statuses) | [ListType.Statuses](https://linqtotwitter.codeplex.com/wikipage?title=Reading List Statuses) |
| [lists/members/destroy](https://dev.twitter.com/docs/api/1.1/post/lists/members/destroy) | [DeleteMemberFromList](https://linqtotwitter.codeplex.com/wikipage?title=Deleting a List Member) |
| [lists/memberships](https://dev.twitter.com/docs/api/1.1/get/lists/memberships) | [ListType.Memberships](https://linqtotwitter.codeplex.com/wikipage?title=Learn What Lists a User is a Member of) |
| [lists/subscribers](https://dev.twitter.com/docs/api/1.1/get/lists/subscribers) | [ListType.Subscribers](https://linqtotwitter.codeplex.com/wikipage?title=Learn What Lists a User Subscribes to) |
| [lists/subscribers/create](https://dev.twitter.com/docs/api/1.1/post/lists/subscribers/create) | [SubscribeToList](https://linqtotwitter.codeplex.com/wikipage?title=Subscribing a User to a List) |
| [lists/subscribers/show](https://dev.twitter.com/docs/api/1.1/get/lists/subscribers/show) | [ListType.IsMember](https://linqtotwitter.codeplex.com/wikipage?title=Checking if a User is a List Member) |
| [lists/subscribers/destroy](https://dev.twitter.com/docs/api/1.1/post/lists/subscribers/destroy) | [UnsubscribeFromList](https://linqtotwitter.codeplex.com/wikipage?title=Deleting a List Subscription) |
| [lists/members/create_all](https://dev.twitter.com/docs/api/1.1/post/lists/members/create_all) | [AddMemberRangeToList](https://linqtotwitter.codeplex.com/wikipage?title=Adding Multiple Members to a List) |
| [lists/members/show](https://dev.twitter.com/docs/api/1.1/get/lists/members/show) | [ListType.IsMember](https://linqtotwitter.codeplex.com/wikipage?title=Checking if a User is a List Member) |
| [lists/members](https://dev.twitter.com/docs/api/1.1/get/lists/members) | [ListType.Members](https://linqtotwitter.codeplex.com/wikipage?title=Getting List Members) |
| [lists/members/create](https://dev.twitter.com/docs/api/1.1/post/lists/members/create) | [AddMemberToList](https://linqtotwitter.codeplex.com/wikipage?title=Adding a Member to a List) |
| [lists/destroy](https://dev.twitter.com/docs/api/1.1/post/lists/destroy) | [DeleteList](https://linqtotwitter.codeplex.com/wikipage?title=Deleting a List) |
| [lists/update](https://dev.twitter.com/docs/api/1.1/post/lists/update) | [UpdateList](https://linqtotwitter.codeplex.com/wikipage?title=Updating a List) |
| [lists/create](https://dev.twitter.com/docs/api/1.1/post/lists/create) | [CreateList](https://linqtotwitter.codeplex.com/wikipage?title=Creating a List) |
| [lists/show](https://dev.twitter.com/docs/api/1.1/get/lists/show) | [ListType.Show](https://linqtotwitter.codeplex.com/wikipage?title=Getting Info on a List) |
| [lists/subscriptions](https://dev.twitter.com/docs/api/1.1/get/lists/subscriptions) | [ListType.Subscriptions](https://linqtotwitter.codeplex.com/wikipage?title=Learn What Lists a User Subscribes to) |
| [lists/members/destroy_all](https://dev.twitter.com/docs/api/1.1/post/lists/members/destroy_all) | [DestroyAllFromList](https://linqtotwitter.codeplex.com/wikipage?title=Deleting Multiple List Members) |
| [lists/ownerships](https://dev.twitter.com/docs/api/1.1/get/lists/ownerships) | [ListType.Ownerships](https://linqtotwitter.codeplex.com/wikipage?title=Finding Owned Lists) |

##### Media

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [media/upload](https://developer.twitter.com/en/docs/media/upload-media/api-reference) | [[Uploading Images and Video]] |
| [media/metadata/create](https://developer.twitter.com/en/docs/media/upload-media/api-reference/post-media-metadata-create) | [[Adding Alt Text]] |

##### Saved Searches

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [saved_searches/list](https://dev.twitter.com/docs/api/1.1/get/saved_searches/list) | [SavedSearchType.Searches](https://linqtotwitter.codeplex.com/wikipage?title=Getting a List of Saved Searches) |
| [saved_searches/show/:id](https://dev.twitter.com/docs/api/1.1/get/saved_searches/show/%3Aid) | [SavedSearchType.Show](https://linqtotwitter.codeplex.com/wikipage?title=Getting Info on a Saved Search) |
| [saved_searches/create](https://dev.twitter.com/docs/api/1.1/post/saved_searches/create) | [CreateSavedSearch](https://linqtotwitter.codeplex.com/wikipage?title=Creating a Saved Search) |
| [saved_searches/destroy/:id](https://dev.twitter.com/docs/api/1.1/post/saved_searches/destroy/%3Aid) | [DestroySavedSearch](https://linqtotwitter.codeplex.com/wikipage?title=Destroying a Saved Search) |

##### Places & Geo

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [geo/id/:place_id](https://dev.twitter.com/docs/api/1.1/get/geo/id/%3Aplace_id) | [GeoType.ID](https://linqtotwitter.codeplex.com/wikipage?title=Getting Details on a Place) |
| [geo/reverse_geocode/show/:id](https://dev.twitter.com/docs/api/1.1/get/geo/reverse_geocode) | [GeoType.Reverse](https://linqtotwitter.codeplex.com/wikipage?title=Performing Reverse Geocode Lookups) |
| [geo/search](https://dev.twitter.com/docs/api/1.1/get/geo/search) | [GeoType.Search](https://linqtotwitter.codeplex.com/wikipage?title=Searching for Places) |
| [geo/similar_places](https://dev.twitter.com/docs/api/1.1/get/geo/similar_places) | [GeoType.SimilarPlaces](https://linqtotwitter.codeplex.com/wikipage?title=Querying Similar Places) |

##### Trends

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [trends/place](https://dev.twitter.com/docs/api/1.1/get/trends/place) | [TrendType.Trend](https://linqtotwitter.codeplex.com/wikipage?title=Getting Twitter Trends) |
| [trends/available](https://dev.twitter.com/docs/api/1.1/get/trends/available) | [TrendType.Available](https://linqtotwitter.codeplex.com/wikipage?title=Retrieving Available Trend Locations) |
| [trends/closest](https://dev.twitter.com/docs/api/1.1/get/trends/closest) | [TrendType.Closest](https://linqtotwitter.codeplex.com/wikipage?title=Getting Closest Trends) |

##### Spam Reporting

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [users/report_spam](https://dev.twitter.com/docs/api/1.1/post/users/report_spam) | [ReportSpam](https://linqtotwitter.codeplex.com/wikipage?title=Sending a Spam Notification) |

##### Help

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [help/configuration](https://dev.twitter.com/docs/api/1.1/get/help/configuration) | [HelpType.Configuration](https://linqtotwitter.codeplex.com/wikipage?title=Getting Configuration Information) |
| [help/languages](https://dev.twitter.com/docs/api/1.1/get/help/languages) | [HelpType.Languages](https://linqtotwitter.codeplex.com/wikipage?title=Retrieving Languages) |
| [help/privacy](https://dev.twitter.com/docs/api/1.1/get/help/privacy) | [HelpType.Privacy](https://linqtotwitter.codeplex.com/wikipage?title=Viewing%20Privacy) |
| [help/tos](https://dev.twitter.com/docs/api/1.1/get/help/tos) | [HelpType.Tos](https://linqtotwitter.codeplex.com/wikipage?title=Viewing%20TOS) |
| [application/rate_limit_status](https://dev.twitter.com/docs/api/1.1/get/application/rate_limit_status) | [HelpType.RateLimits](https://linqtotwitter.codeplex.com/wikipage?title=Getting Rate Limits) |

##### Mutes

| Twitter API | LINQ to Twitter |
|-------------|-----------------|
| [mutes/users/ids](https://dev.twitter.com/rest/reference/get/mutes/users/ids) | [MuteType.IDs](https://linqtotwitter.codeplex.com/wikipage?title=Getting%20Muted%20IDs&referringTitle=Muting%20Users) |
| [mutes/users/list](https://dev.twitter.com/rest/reference/get/mutes/users/list) | [MuteType.List](https://linqtotwitter.codeplex.com/wikipage?title=Getting%20Muted%20Users&referringTitle=Muting%20Users) |
| [mutes/users/create](https://dev.twitter.com/rest/reference/post/mutes/users/create) | [MuteAsync](https://linqtotwitter.codeplex.com/wikipage?title=Mute%20a%20User&referringTitle=Muting%20Users) |
| [mutes/users/destroy](https://dev.twitter.com/rest/reference/post/mutes/users/destroy) | [UnMuteAsync](https://linqtotwitter.codeplex.com/wikipage?title=Unmute%20a%20User&referringTitle=Muting%20Users) |

*Twitter API:* [REST API v1.1](https://dev.twitter.com/docs/api/1.1)