|Info|Description|
|----|-----------|
|url|/mapi/(version)/order/slot|
|method|GET|
|authentication required|Yes|

### Request Parameters
 * ```order_id``` - integer

### Response Parameters
 * ```slots``` - JSON Array
 * ```slot_expiry_msg``` - String
 * ```change_slot_policy``` - String
 * ```orders``` - JSON Array
 * ```know_more``` - String

### Sample Response

```

{
  "status": 0,
  "message": "success",
  "response": {
    "slots": [
      {
        "available": true,
        "slot_id": 1,
        "display": {
          "date": "Thu, 04-05-17",
          "time": "7:00 AM-9:30 AM"
        },
        "slot_date": "04-05-17"
      },
      {
        "available": true,
        "slot_id": 5,
        "display": {
          "date": "Thu, 04-05-17",
          "time": "9:30 AM-12:00 PM"
        },
        "slot_date": "04-05-17"
      },...
    ],
    "slot_expiry_msg": "5 min",
    "know_more": "",
    "change_slot_policy": "",
    "orders": [
      {
        "order_type": "Normal",
        "order_id": "24294543",
        "slot_info": {
          "date": "Wed 03 May 2017",
          "time": "07:30 pm - 10:00 pm"
        },
        "address": {
          "residential_complex": "2nd floor , cv raman nagar",
          "mobile": "1111111111",
          "city": "Bangalore",
          "name": "Anil Yadav Delyver",
          "area": "Indiranagar",
          "landmark": "maruti service center",
          "address1": "bigbasket ho3",
          "address2": "near gopalan signature mall rmz infinity",
          "zipcode": 560038
        },
        "order_status": "Order Placed",
        "order_number": "MBO-24294543-270417"
      }
    ]
  }
}

```

