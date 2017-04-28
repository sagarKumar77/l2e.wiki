|Info|Description|
|----------|-----------------|
|url|/mapi/(version)/member/login/social/|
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
