|Info|Description|
|----|-----------|
|url|/mapi/(version)/places|
|method|GET|
|authentication required|Yes|

fields=[%22display_name%22,%22pincode%22,%22street%22,%22landmark%22]&limit=5

### Request Parameters
 * ```city_id``` - integer
 * ```type``` - String
 * ```term``` - String
 * ```field``` - Array of String
 * ```limit``` - integer 

### Sample Response

```
{
  "response": {
    "results": [
      {
        "pincode": "560001",
        "street": "",
        "display_name": "Vittal Mallya Road",
        "landmark": ""
      },
      {
        "pincode": "560072",
        "street": "",
        "display_name": "Vijay Nagar",
        "landmark": ""
      },
      {
        "pincode": "560064",
        "street": "",
        "display_name": "Vinayaka Nagar",
        "landmark": ""
      },
      {
        "pincode": "560039",
        "street": "",
        "display_name": "Vinayaka Extension",
        "landmark": ""
      },
      {
        "pincode": "560066",
        "street": "",
        "display_name": "Vijay Nagar-Whitefield",
        "landmark": ""
      },
      {
        "other_area": true,
        "display_name": "Other Areas"
      }
    ]
  }
}
```