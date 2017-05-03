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
