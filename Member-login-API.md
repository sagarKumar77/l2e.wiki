|Info|Description|
|----------|-----------------|
|url|/mapi/(version)/member/login/|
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
