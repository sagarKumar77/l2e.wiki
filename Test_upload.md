|Info|Description|
|----|-----------|
|url|/mapi/(version)/address/create|
|method|POST|
|authentication required|Yes|

### Request Parameters
 * ```is_default``` - boolean
 * ```landmark``` - String
 * ```city_id``` - integer
 * ```contact_no``` - integer
 * ```address_1``` - String
 * ```last_name``` - String
 * ```residential_complex``` - String
 * ```nick``` - String
 * ```pin``` - integer
 * ```address_2``` - String
 * ```area``` - String
 * ```first_name``` - String

### Sample Response

```

{
  "status": 0,
  "message": "success",
  "response": {
    "success": true,
    "address": {
      "residential_complex": "Test1",
      "contact_no": "9738749877",
      "first_name": "SAGAR KUMAR",
      "last_name": "H N",
      "is_partial": false,
      "pin": "560097",
      "area": "Vidyaranyapura HMT Layout",
      "city_id": 1,
      "is_selected": false,
      "is_default": false,
      "city_name": "Bangalore",
      "address_1": "#7777",
      "address_2": "",
      "landmark": "",
      "nick": "",
      "id": 47262909,
      "is_express": true
    }
  }
}

```
