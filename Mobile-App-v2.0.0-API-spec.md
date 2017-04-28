# Prerequisites
* All API calls will be made over https. Any API endpoint accessed over http will return a response with a HTTP 403 Forbidden status code.
* All API calls except cities and register-device call should include a _bb_vid cookie, this cookie is set on the first registerDevice call. Any API methods called without the _bb_vid cookie will return a response with a HTTP 417 Expectation Failed status code.
* Rate limiting might be implemented in the future. When a request is rate limited by the server, a HTTP 429 Too Many Requests response is returned.

# API base URL
* API base URL is /mapi/v2.0.0/
 * e.g. product-list API will be /mapi/v2.0.0/product-list/
* We follow semantic versioning for API URLs
 * The version format is v<major_ver>.<minor_ver>.<patch_ver>
 * The final RTM build of the apps should ship with API version v2.0.0"

# BBAUTHTOKEN
login, if successful returns an opaque string which should be sent along with all further authenticated API calls as an additional HTTP cookie named BBAUTHTOKEN. API end-points which require authentication will return a HTTP 401 Unauthorized response if this cookie is missing. For API end points where authentication is optional, a request will be treated as unauthenticated if the BBAUTHTOKEN cookie is missing. If the token is past its validity, the server returns a HTTP 401 Unauthorized (like in the case where the BBAUTHTOKEN cookie is missing). A client must always show the appropriate login screen, should it receive a HTTP 401 response for any api call.

# Error Codes
|Error Type|Error Description|
|----------|-----------------|
|100|potential_order_slot_expired|
|101|internal_server_error|
|102|captcha_error|
|103|invalid_field|
|104|invalid_user|
|105|email_already_exists|
|106|cart_not_exists_error|
|107|invalid_user_pass|
|108|potiential_order_expired|
|109|invalid_evoucher|
|110|login_required|
|111|order_not_exist|
|112|basket_empty|
|113|no_cart_items|
|114|list_slug_missing|
|115|product_does_not_exist|
|116|email_does_not_exist|
|117|list_with_name_already_exists|
|118|missing_required_field|
|119|invalid_input|
|120|vid_not_found|
|121|server_error|
|122|membershoppinglist_does_not_exist|
|123|promo_does_not_exist|
|124|promo_category_does_not_exist|
|125|promo_criteria_set_does_not_exist|
|126|promo_is_not_active|
|127|invalid_promo|
|130|empty_address|
|180|number_in_user|
|181|otp_needed|
|182|otp_invalid|
|183|No account exists for the given email|
|184|No more quantity of the given product can|
