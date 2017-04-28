# [cities](https://github.com/sagarKumar77/l2e/wiki/Cities-API) 

The details of all the cities which BigBasket is serving

|Info|Description|
|----------|-----------------|
|url|"/mapi/v2.0.0/cities/"|
|method|GET|
|response|JSON array, where each object in the array has "name", "id" and "phone"|
|authentication required|No|

Sample Response
```json
[{"phone": "+91 80 3355 1000", "name": "Bangalore", "id": 1},
 {"phone": "+91 40 3355 1000", "name": "Hyderabad", "id": 3},
 {"phone": "+91 22 3355 1000", "name": "Mumbai", "id": 4},
 {"phone": "+91 20 3355 1000", "name": "Pune", "id": 5},
 {"phone": "+91 44 3355 1000", "name": "Chennai", "id": 6}]
```

## change-city 
#### API currently unused

|Info|Description|
|----------|-----------------|
|url|/mapi/v2.0.0/change-city/|
|method|GET|
|Request Params|new_city_id|
|Response|A JSON object with status -> "OK"/"ERROR". If status is "ERROR" message will contain the error message.|
|authentication required|No|

Sample response
```json
{"status": "OK"}
```

## register-device

|Info|Description|
|----------|-----------------|
|url|/mapi/v2.0.0/register-device/|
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
    "visitor_id": "MzE1MjQ2NTQ0Mw==",
    "settings": {}
}
```

## get-area-info
#### API currently unused

|Info|Description|
|----------|-----------------|
|url|/mapi/v2.0.0/get-area-info/|
|method|GET|

Response ->
```
{ "status": <integer>,
  "message": <string>,
  "response" : { 
  "pincode_map": a javascript object mapping pin codes (integers) to javascript arrays of area names.
   }
}
```

Sample "pincode_map" ->
```json
{
   "pincode_map": {
       "560001": [
           "Bangalore G.P.O",
           "Mahatma Gandhi Road",
           "Vittal Mallya Road",
           "St. Marks Road",
           "Shivajinagar",
           "Race Course Road"
       ],
       "560002": [
           "Bangalore City H.O",
           "Avenue Road"
       ],
       "560003": [
           "Malleswaram"
       ]
   },
```

## update-version-number

|Info|Description|
|----------|-----------------|
|url|/mapi/v2.0.0/update-version-number/|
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


### register-member
#### API currently unused

|Info|Description|
|----------|-----------------|
|url|/mapi/v2.0.0/member/create/|
|method|POST|
|Request Body Params|user_details:A JSON with the registration details|
|Response Params|JSON object with status, visitor_id, message, error_type, bb_token, settings.|

user_details will have these fields:

|Key Name|Key description|
|--------|---------------|
|email|String|
|password|String|
|first_name|String|
|last_name|String|
|city_id|Integer|

Response Description

* status -> "OK" | "ERROR" if status is "ERROR" message will contain the error message.
* visitor_id: This value may be ignored by the client, since it’s also set in the HTTP Cookie.
* m_id -> String, represents the member identifier
* message: A human readable error message. Sent if status is not “OK”.
* error_type: Sent iff status is not “OK”. One of the following: “internal_server_error”, “captcha_error”, “invalid_field”, “invalid_user”, “email_already_exists”
* bb_token: The aforementioned BBAUTHTOKEN to be sent with all subsequent requests. A successful registration call will also implicitly log the user in. bb_token will not be sent if the status is not “OK”.

## login

|Info|Description|
|----------|-----------------|
|url|/mapi/v2.0.0/member/login/|
|method|POST|
|Request Body Params|email & password|
|Response Params|JSON object with status, visitor_id, message, error_type, bb_token, settings, user_details

Response Description:

* status -> "OK" | "ERROR" if status is "ERROR" message will contain the error message.
* visitor_id: This value may be ignored by the client, since it’s also set in the HTTP Cookie.
* m_id -> String, represents the member identifier
* message: A human readable error message. Sent only if status is not “OK”.
* error_type: Sent only if status is not “OK”. One of the following: “internal_server_error”, “invalid_user_pass” (this is deliberately ambiguous)
* bb_token: The aforementioned X-BB-Auth-Token to be sent with all subsequent requests. A successful registration call will also implicitly log the user in. bb_token will not be sent if the status is not “OK”.
* user_details -> User details (TBD)

## social-login

|Info|Description|
|----------|-----------------|
|url|/mapi/v2.0.0/member/login/social/|
|method|POST|
|Request Body Params|social_login_type & social_login_params|
|Response|In case the account with the email specified in social_login_params is not found, an error code of 183 (member not registered) is returned. Otherwise, same response as _login_ is returned

Request Body Params Description:

* social_login_type - String, and can have following values:-
 * gp (For Google Plus)
 * fb (For Facebook)
* social_login_params - Json, with following attributes
 * email - String (Mandatory)
 * gender - String (optional)
 * link - String, corresponding gplus/facebook profile link (optional)
 * id - String, social account unique ID (optional)
 * verified - boolean, indicates whether the account is verified

## social-register-member
|url|/mapi/v2.0.0/member/member/login/social/|
Same as /login/social/ API but takes an additional request parameter, "city_id".