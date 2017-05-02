|Info|Description|
|----|-----------|
|url|/mapi/(version)/voucher/delete|
|method|POST|
|authentication required|Yes|

referrer=co.delivery-options&p_order_id=29227231&wallet=1&is_forgot_voucher=0

### Request Parameters
 * ```p_order_id``` - String
 * ```is_forgot_voucher``` - integer

### Response Parameters

 * ```c_summary``` - JSON Object
 * ```order_details``` - JSON Object
 * ```wallet_option``` - JSON Object
 * ```credit_details``` - JSON Array

### Sample Response

```
{
  "status": 0,
  "message": "success",
  "c_summary": {
    "saving": "0.00",
    "total": "656.00",
    "num_items": 2
  },
  "response": {
    "delivery_token": "0",
    "order_details": {
      "total_items": "2",
      "delivery_charge": 30.0,
      "total_saving": "0",
      "sub_total": 656.0,
      "final_total": 686.0
    },
    "wallet_option": {
      "msg": "Use wallet amount for payment",
      "state": "disabled",
      "balance": "0.00"
    },
    "credit_details": [
      
    ]
  }
}
```