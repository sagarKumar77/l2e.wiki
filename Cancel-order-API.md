|Info|Description|
|----|-----------|
|url|/mapi/(version)/product/list/|
|method|POST|
|authentication required|Yes|

### Request Parameters
 * ```order_id``` - String
 * ```reason_id``` - String

### Response Parameters
 * ```slot_info``` - JSON Object
 * ```order_details``` - JSON Object
 * ```order_number``` - String
 * ```cancel_charge_msg``` - String

### Sample Response

```

{
  "status": 0,
  "message": "success",
  "response": {
    "slot_info": {
      "date": "Sat 29 Apr 2017",
      "time": "07:00 am - 09:30 am"
    },
    "order_details": {
      "cancel_charge": "",
      "refund_amount": "",
      "final_total": "327.00"
    },
    "order_number": "MBO-24294545-280417",
    "cancel_charge_msg": ""
  }
}

```