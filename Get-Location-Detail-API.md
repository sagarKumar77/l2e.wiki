|Info|Description|
|----|-----------|
|url|/mapi/(version)/get-location-detail/|
|method|GET|
|authentication required|No|

**Request Parameters**
* ```lat``` - Map Latitude
* ```lng``` - Map longitude

**Response Parameters**
* ```addresses``` - Json Object:
```

    {
        'lat': <double>,
        'lng': <double>,
        'area': <string>,
        'city_name': <string>,
        'city_id': <integer>,
        'pin': <string>
    }

```