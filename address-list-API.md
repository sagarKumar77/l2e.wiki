|Info|Description|
|----|-----------|
|url|/mapi/(version)/address/list|
|method|GET|
|authentication required|Yes|

### Response Parameters
 * ```addresses``` - JSON Array 

### Sample Response

```
{
  "status": 0,
  "message": "success",
  "response": {
    "addresses": [
      {
        "residential_complex": "Test1",
        "contact_no": "9738749877",
        "first_name": "SAGAR KUMAR",
        "last_name": "H N",
        "is_partial": false,
        "pin": 560097,
        "area": "Vidyaranyapura HMT Layout",
        "city_id": 1,
        "is_selected": true,
        "is_default": false,
        "city_name": "Bangalore",
        "address_1": "#777",
        "address_2": "",
        "landmark": "",
        "nick": "",
        "id": 47255919,
        "is_express": true
      },
      {
        "residential_complex": "IYENGAR ARCADE",
        "contact_no": "9738749877",
        "first_name": "SAGAR KUMAR",
        "last_name": "H N",
        "is_partial": false,
        "pin": 560097,
        "area": "6th Block,  HMT Layout, Vidyaranyapura",
        "city_id": 1,
        "is_selected": false,
        "is_default": true,
        "city_name": "Bangalore",
        "address_1": "#952, Flat No. 402",
        "address_2": "",
        "landmark": "Durga Parmeshwari Temple",
        "nick": "Home",
        "id": 46470100,
        "is_express": true
      }
    ]
  }
}
```