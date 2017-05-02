|Info|Description|
|----|-----------|
|url|/mapi/(version)/cart/summary|
|method|GET|
|authentication required|No|

### Response Parameters
 * ```c_summary``` - JSON Object 
 * ```cart_info``` - JSON Object

### Sample Response

```
{
  "status": "OK",
  "response": {
    "c_summary": {
      "saving": "180.00",
      "total": "493.00",
      "num_items": 4
    },
    "cart_info": {
      "10000804": 1,
      "10000444": 4,
      "10000102": 1,
      "10000148": 2
    }
  }
}
```