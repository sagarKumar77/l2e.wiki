|Info|Description|
|----------|-----------------|
|url|/mapi/(version)/register-device/|
|method|POST|
|Request Body Params|device_id,city_id,properties|
|Response|JSON object with status, visitor_id|

|Request Params| Description|
|--------------|------------|
|device_id| The device's UUID|
|city_id| city chosen in the app|
|properties| a JSON object with the following keys: platform, os_name, os_version, app_version, device_make, device_model, screen_resolution, screen_dpi.|

Sample Response
```json
{
  "status": "OK",
  "message": null,
  "visitor_id": "Mjk1NDkyMTUwNg==",
  "settings": {
    "enable_member_referral": true
  }
}
```
