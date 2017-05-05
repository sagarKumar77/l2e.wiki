|Info|Description|
|----|-----------|
|url|/mapi/(version)/get-app-data-dynamic/|
|method|POST|
|authentication required|No|

###### _This API is called every 2 minutes (when the app is alive)._

**Response Parameters**
* ```add_to_basket_post_params``` - Json-array of strings that client should pass from ```seller_info``` in product list
e.g.
```
["type", "store_id"]
```
* ```addresses``` - Json array of addresses.
```
[
    {
        "nick": <string>,
        "id": <string>, (Represents address-id)
        "lat": <double>,
        "lng": <double>,
        "area": <string>,
        "city_name": <string>,
        "city_id": <integer>,
        "pin": <string>
    }
]
```

* ```is_contextual_mode``` - Boolean, indicates the AB Mode
* ```mode_name```- String, represents the AB mode text, that can be used in analytics.
* ```express_availability``` - String, indicates the time in which person will get express orders
* ```store_availability_map``` - Json object 
```
{
    <string>: <string>,
}
```
* ```speciality_stores_info``` - Json objects of ri_id and store details
```
{
<string>: {'category' : <string>,
           'store_id': <string>,
           'store_url': <string>,
           'address1': <string>,
           'address2': <string>,
           'store_name': <string>,
           'store_logo': <string>,
           'store_description': <string>
           },...
}

```

* ```selected_address``` - Json objects of current address detail
```
{
    'id' : <string>,
    'contact_area': <string>,
    'city_name': <string>,
    'city_id': <string>,
    'nick': <string>,
    'area': <string>,
    'pin': <string>,
    'is_partial': <boolean>,
    'address_1': <string>,
    'address_2': <string>,
    'residential_complex': <string>,
    'landmark': <string>,
    'contact_no': <string>,
    'first_name': <string>,
    'last_name': <string>,
    'is_express': <boolean>
}

```

### Sample Response

```json

{
  "status": 0,
  "message": "success",
  "response": {
    "add_to_basket_post_params": [
      "availability_info_id",
      "store_id"
    ],
    "order_feedback": {
      
    },
    "is_contextual_mode": false,
    "mode_name": "B",
    "cookies": {
      "_bb_cid": "1",
      "_bb_nhid": "119",
      "_bb_dsid": "303",
      "_bb_loid": "283"
    },
    "speciality_stores_info": {
      "122": {
        "category": "sweets-savouries",
        "variable_weight_percentage": 0,
        "store_id": "38",
        "store_url": "/store/s/bansuri-sweets-koramangala/",
        "display_location": "The Traditional Rajasthani & Bengali Sweets",
        "store_name": "Bansuri Sweets, Koramangala",
        "store_logo": "http://www.bigbasket.com/media/uploads/speciality_store/logo38Banusri.jpg",
        "store_description": "The Traditional Rajasthani &..."
      },...
    },
    "addresses": [
      {
        "nick": "",
        "city_name": "Bangalore",
        "pin": "",
        "city_id": 1,
        "area": "880, 12th Main Rd, Koramangala 3 Block",
        "lat": 12.9280882,
        "is_partial": true,
        "lng": 77.6267926,
        "id": "47084932",
        "slot": "STANDARD: Tomorrow, 5:00 PM to 7:30 PM"
      },...
    ],
    "selected_address": {
      "residential_complex": "",
      "nick": "",
      "first_name": "SAGAR KUMAR",
      "last_name": "H N",
      "is_partial": true,
      "pin": "",
      "area": "880, 12th Main Rd, Koramangala 3 Block",
      "city_id": 1,
      "contact_area": "880, 12th Main Rd, Koramangala 3 Block",
      "contact_no": "",
      "landmark": "",
      "city_name": "Bangalore",
      "address_1": "",
      "address_2": "",
      "lat": 12.9280882,
      "lng": 77.6267926,
      "shadow_city_id": 1,
      "id": "47084932",
      "is_express": true
    },
    "store_availability_map": {
      "1.1": "Tomorrow Evening",
      "1.27": "Tomorrow Evening",
      "1.93": "",
      "77.57": "In 90 minutes",
      "77.57.OOSM": "Out Of Stock",
      "77.2117": "Today Evening",
      "122.121": "Today 11:00AM - 12:00PM",
      "126.121": "Today 11:00AM - 12:00PM",
      "129.121": "Today 11:00AM - 12:00PM",
      "149.121": "Today 12:00PM - 1:00PM",
      "168.121": "In 90 minutes",
      "169.121": "In 90 minutes",
      "170.121": "Today 11:00AM - 12:00PM",
      "194.121": "Today 11:00AM - 12:00PM",
      "260.121": "Today 11:00AM - 12:00PM",
      "269.121": "In 90 minutes",
      "273.121": "In 90 minutes",
      "302.121": "In 90 minutes",
      "512.121": "Today 11:00AM - 12:00PM",
      "1249.121": "Today 11:00AM - 12:00PM",
      "1348.121": "Today 12:00PM - 1:00PM",
      "1585.121": "In 120 minutes",
      "2615.121": "In 90 minutes",
      "2700.121": "In 90 minutes",
      "2752.121": "Today 11:00AM - 12:00PM",
      "3323.121": "Today 11:00AM - 12:00PM",
      "3431.121": "Today 11:00AM - 12:00PM",
      "3503.121": "Today 11:00AM - 12:00PM",
      "3882.121": "In 90 minutes",
      "3976.121": "In 90 minu 05-05 09:35:34.462 3246-3511/? D/OkHttp: tes",
      "4054.121": "In 90 minutes",
      "4466.121": "In 90 minutes",
      "4646.121": "In 150 minutes",
      "4758.121": "Today 12:00PM - 1:00PM",
      "4761.121": "In 90 minutes",
      "NFS": ""
    },
    "express_availability": "\nEXPRESS: In 90 minutes",
    "pl_capability": 3
  }
}

```