## c-incr-i API

|Info|Description|
|----|-----------|
|url|/mapi/(version)/c-incr-i|
|method|POST|
|authentication required|No|

referrer=pl.pc.grocery-staples.all&prod_id=10000444&qty=1&store_id=77&city_id=1&availability_info_id=77.57

### Request Parameters
 * ```referrer``` - String
 * ```prod_id``` - String
 * ```qty``` - String
 * ```store_id``` - String
 * ```city_id``` - String
 * ```availability_info_id``` - String

### Response Parameters
 * ```sku``` - JSON Object 
 * ```c_summary``` - JSON Object

### Sample Response
```
{
  "status": "OK",
  "response": {
    "sku": {
      "tot_qty": 2,
      "pslug": "toor-dalarhar-dal-desi",
      "tot_p": "112.0000",
      "tot_s": "48.0000",
      "unit_p": "56.00"
    },
    "c_summary": {
      "savings": "0",
      "total": "0",
      "num_items": "1"
    }
  }
}
```