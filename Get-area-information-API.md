|Info|Description|
|----------|-----------------|
|url|/mapi/(version)/get-area-info/|
|method|GET|

Response ->
```
{ "status": <integer>,
  "message": <string>,
  "response" : { 
  "pincode_map": a javascript object mapping pin codes (integers) to javascript arrays of area names.
   }
}
```

Sample "pincode_map" ->
```json
{
   "pincode_map": {
       "560001": [
           "Bangalore G.P.O",
           "Mahatma Gandhi Road",
           "Vittal Mallya Road",
           "St. Marks Road",
           "Shivajinagar",
           "Race Course Road"
       ],
       "560002": [
           "Bangalore City H.O",
           "Avenue Road"
       ],
       "560003": [
           "Malleswaram"
       ]
   },
```
