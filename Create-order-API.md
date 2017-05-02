|Info|Description|
|----|-----------|
|url|/mapi/(version)/order/create|
|method|POST|
|authentication required|Yes|

### Request Parameters
 * ```p_order_id``` - String
 * ```payment_method``` - String
 * ```wallet``` - integer

### Response Parameters
 * ```redirect_to_pg``` - Boolean
 * ```add_more_link``` - String
 * ```show_map``` - integer
 * ```orders``` - JSON Array
 * ```add_more_msg``` - String

### Sample Response

```
{
  "status": "OK",
  "response": {
    "redirect_to_pg": false,
    "add_more_link": "http://release.bigbasket.com/order/slot_close_time_page/?order_id=24294547",
    "show_map": 0,
    "orders": [
      {
        "can_pay": true,
        "items_count": 2,
        "order_value": "666.0",
        "payment_method": "Cash On Delivery",
        "fulfillment_info": {
          "tc2": "",
          "actual_fulfillment_id": "",
          "display_name": "Standard Delivery",
          "fulfillment_id": 1,
          "icon_url": null,
          "fulfilled_by_info_page": "",
          "tc1": "",
          "type": "normal",
          "fulfilled_by": "Sold & fulfilled by Bigbasket"
        },
        "order_id": "24294547",
        "slot_info": {
          "date": "Wed 03 May 2017",
          "time": "07:00 am - 09:30 am"
        },
        "voucher": "autotest1",
        "order_status": "Order Placed",
        "order_number": "MBVO-24294547-020517",
        "order_type": "Voucher"
      }
    ],
    "add_more_msg": "Did you forget an item? Now you can place add-on order in the same slot without additional cost."
  }
}
``` 
