|Info|Description|
|----|-----------|
|url|/mapi/(version)/get-app-data|
|method|GET|
|authentication required|No|

###### _This API is called every 6 hours._

### Request Parameters

* ```cee_feedback_reasons``` - JSON Array
* ```top_search``` - Array of String 
* ```user_details``` - JSON Object
* ```hdfc_power_pay_expiry``` - integer
* ```city_cache_expiry``` - integer
* ```capabilities``` - JSON Object

```
{
    "enable_rating": Boolean
    "enable_newrelic": <boolean>
    "enable_moengage": <boolean>
    "enable_konotor": <boolean>
    "multicity_enabled": <boolean>
    "enable_localytics": <boolean>
    "enable_fb_logger": <boolean>
}
``` 

* ```my_savings``` - JSON Object
* ```app_update``` - JSON Object

```
{
    "v_expiry_date": <String>
    "why_upgrade_to_v": <string>
    "latest_app_v": <String>
}
``` 

### Sample Response
```
"response": {
  "cee_feedback_reasons": [
    {
      "msg": "Late Delivery",
      "id": "2"
    },
    {
      "msg": "Product Quality",
      "id": "3"
    },
    {
      "msg": "Missing Items",
      "id": "1"
    },...
  ],
  "top_search": [
    "sugar",
    "patanjali",
    "bread",
    "rice",
    "milk",
    "salt",
    "eggs",
    "atta",
    "ghee",
    "oil",
    "onion",...
  ],
  "user_details": {
    "first_name": "SAGAR KUMAR",
    "last_name": "H N",
    "full_name": "SAGAR KUMAR H N",
    "is_kirana": false,
    "analytics": {
      "dob": null,
      "mobile_number": "9738749877",
      "hub": "yeshwanthpur",
      "created_on": "04-21-2017",
      "gender": "Male",
      "city": "Bangalore",
      "city_id": 1
    },
    "has_appvirality": 1
  },
  "hdfc_power_pay_expiry": 360,
  "city_cache_expiry": 7,
  "capabilities": {
    "enable_member_referral": true,
    "enable_rating": true,
    "exchange_order": true,
    "cancel_order": true,
    "change_slot": true,
    "multicity_enabled": true,
    "enable_moengage": true,
    "enable_localytics": true,
    "enable_fb_logger": true,
    "enable_newrelic": true,
    "enable_snowplow": true
  },
  "my_savings": {
    "no_savings": "Rs. 51235",
    "id": 0
  },
  "app_update": {
    "v_expiry_date": null,
    "why_upgrade_to_v": "",
    "latest_app_v": ""
  }
}
```