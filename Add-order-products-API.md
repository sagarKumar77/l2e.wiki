|Info|Description|
|----|-----------|
|url|/mapi/(version)/add-order-products|
|method|POST|
|authentication required|Yes|

### Request Parameters
 * ```order_id``` - integer

### Response Parameters
 * ```cart_info``` - JSON Object
 * ```savings``` - String
 * ```total``` - String
 * ```num_items``` - String

### Sample Response

```

{
  "status": "OK",
  "cart_info": {
    "245504": 1,
    "104860": 4
  },
  "savings": "0.00",
  "total": "0.00",
  "num_items": "0"
}

```