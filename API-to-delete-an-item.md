|Info|Description|
|----|-----------|
|url|/mapi/(version)/c-set-i|
|method|POST|
|authentication required|No|

### Request Parameters
 * ```prod_id``` - String
 * ```qty``` - integer
 * ```store_id``` - String
 * ```city_id``` - integer
 * ```availability_info_id``` - String

### Response Parameters
 * ```c_summary``` - JSON Object

### Sample Response

```
{
  "status": "OK",
  "response": {
    "c_summary": {
      "total": 99,
      "savings": 56,
      "num_items": 1
    }
  }
}
```