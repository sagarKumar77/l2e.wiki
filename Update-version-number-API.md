|Info|Description|
|----------|-----------------|
|url|/mapi/(version)/update-version-number/|
|method|POST|

Request Body Params:

|Key Name|Key Description|
|--------|---------------|
|device_id|The device's UUID|
|app_version|application version|

Response Params:

* JSON object with status, response
 * status -> 0
 * analytics & konotor data (TBD)
