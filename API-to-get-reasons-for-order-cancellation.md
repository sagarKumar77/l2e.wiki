|Info|Description|
|----|-----------|
|url|/mapi/(version)/order/cancel-reason|
|method|GET|
|authentication required|Yes|

### Request Parameters
 * ```order_id``` - integer

### Response Parameters
 * ```cancel_charge_msg_link``` - String
 * ```reasons``` - JSON Array
 * ```cancel_charge_msg``` - String
 * ```alert_msg``` - String

### Sample Response

```

{
  "status": 0,
  "message": "success",
  "response": {
    "cancel_charge_msg_link": "",
    "reasons": [
      {
        "msg": "I am not at home",
        "footer_item": {
          "destination": {
            "dest_type": "slot_change",
            "dest_slug": "order_id=24294545"
          },
          "footer_msg": "Not at home? You can change the order delivery slot to a convenient time.",
          "footer_msg_link": "",
          "title": {
            "text": "CHANGE SLOT"
          }
        },
        "id": 38
      },
      {
        "msg": "I placed a wrong order",
        "footer_item": {
          "destination": {
            "dest_type": "call_us",
            "dest_slug": ""
          },
          "footer_msg": "You can now return/exchange/cancel items from your order that were wrongly placed.",
          "footer_msg_link": "",
          "title": {
            "text": "CALL US"
          }
        },
        "id": 39
      },
      {
        "msg": "I forgot to add additional products/items",
        "footer_item": {
          "destination": {
            "dest_type": "home",
            "dest_slug": ""
          },
          "footer_msg": "You can add items to your existing order by placing an add on order.",
          "footer_msg_link": "",
          "title": {
            "text": "CONTINUE SHOPPING"
          }
        },
        "id": 41
      }
    ],
    "cancel_charge_msg": "* Cancellation charges may be applicable.",
    "alert_msg": ""
  }
}

```