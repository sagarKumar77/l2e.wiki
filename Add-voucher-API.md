|Info|Description|
|----|-----------|
|url|/mapi/(version)/voucher/add|
|method|POST|
|authentication required|Yes|

### Request Parameters
 * ```p_order_id``` - String
 * ```evoucher_code``` - String

### Response Parameters
 * ```order_details``` - JSON Object
 * ```wallet_option``` - JSON Object
 * ```credit_details``` - JSON Array

### Sample Response

```
{
  "status": 0,
  "message": "",
  "response": {
    "delivery_token": "0",
    "order_details": {
      "total_items": "2",
      "delivery_charge": 30.0,
      "total_saving": "20.00",
      "sub_total": 656.0,
      "final_total": 666.0
    },
    "wallet_option": {
      "msg": "Use wallet amount for payment",
      "state": "disabled",
      "balance": "0.00"
    },
    "credit_details": [
      {
        "credit_value": "-20.00",
        "type": "evoucher",
        "mesg": "eVoucher \"autotest1\" redemption"
      }
    ]
  }
}
```