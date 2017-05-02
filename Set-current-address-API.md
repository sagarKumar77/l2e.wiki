|Info|Description|
|----|-----------|
|url|/mapi/(version)/set-current-address/|
|method|POST|
|authentication required|No|

**Request Parameters**
* ```is_transient``` - Pass, "1" when in transient mode, otherwise either pass "0" or just skip this field.
* ```id``` (Address-id, Only applicable for member)
* ```lat``` - Map Latitude (Only applicable for visitor)
* ```lng``` - Map longitude (Only applicable for visitor)

###### _Response Parameters when is_transient = 1_
* ```has_qc_errors``` - boolean
* ```qc_validation_errors_data``` - Json Array
```
[
    {
        'reserved_q': <string>,
        'original_q': <string>,
        'reason': <string>,
        'product': <Product Json Object>
    },...
]
```
* ```title``` - String
* ```msg``` - String

If either of ```title```, ```msg``` or ```has_qc_errors``` is present, then show the city change dialog and if user chooses ```Review Basket``` then call ```co-update-basket``` API to change the city.

###### _Response parameters when is_transient != 1_
* ```addresses``` - Json array:
```
[ 
    {
        'id': <string>, (Represents the address-id),
        'lat': <double>,
        'lng': <double>,
        'area': <string>,
        'city_name': <string>,
        'city_id': <integer>,
        'pin': <string>
    }
]
```
