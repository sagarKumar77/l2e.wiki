|Info|Description|
|----------|-----------------|
|url|/mapi/(version)/member/create/|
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
