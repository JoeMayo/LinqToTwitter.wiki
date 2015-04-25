#### Updating a Delivery Device

Update a user's delivery device.

##### Signature:

```c#
public async Task<Account> UpdateDeliveryDeviceAsync(
    DeviceType device, bool includeEntitites)  
```

##### Parameters/Filters:

| Name | Purpose | Type | Required |
|------|---------|------|----------|
| device | Which device to use | DeviceType | yes |
| includeEntities | Include Twitter entities | bool | no |

*Return Type:* [[User|User Entity]]

##### v3.0 Example:

```c#
            Account acct = 
                await twitterCtx.UpdateDeliveryDeviceAsync(
                    DeviceType.None, null);

            if (acct != null && acct.User != null)
                Console.WriteLine("Update for: ", acct.User.ScreenNameResponse); 
```

##### v2.1 Example:

```c#
            DeviceType sms = DeviceType.Sms;

            var deliver = twitterCtx.UpdateDeliveryDevice(sms, true);

            Console.WriteLine("Delivery Device: {0}", sms);
```

*Twitter API:* [account/update_delivery_device](https://dev.twitter.com/docs/api/1.1/post/account/update_delivery_device)