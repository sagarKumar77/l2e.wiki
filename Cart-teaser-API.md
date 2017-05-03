|Info|Description|
|----|-----------|
|url|/mapi/(version)/cart/teaser|
|method|GET|
|authentication required|Yes|

### Response Parameters
 * ```destination``` - JSON Object
 * ```description``` - JSON Object
 * ```title``` - JSON Object

### Sample Response

```

{
  "status": 0,
  "message": "success",
  "response": {
    "destination": {
      "dest_type": "product_group",
      "dest_slug": "type=dyf"
    },
    "description": {
      "text": "Muskmelon, Kiwi - Green and More"
    },
    "title": {
      "text": "Did you forget?"
    }
  }
}

```