|Info|Description|
|----|-----------|
|url|/mapi/(version)/order/invoice/?referrer=order-history&order_id=26153497|
|method|GET|
|authentication required|Yes|

### Request Parameters
 * ```order_id``` - integer

### Response Parameters
 * ```can_pay``` - boolean
 * ```comments``` - String
 * ```credit_details``` - JSON Array
 * ```flags``` - JSON Array
 * ```fulfillment_info``` - JSON Object
 * ```invoice_number``` - integer
 * ```invoice_url``` - String
 * ```items``` - JSON Array
 * ```member_details``` - JSON Object
 * ```order_details``` - JSON Object
 * ```order_id``` - integer
 * ```order_number``` - String
 * ```slot_info``` - JSON Object

### Sample Response

```
"response": {
  "can_pay": false,
  "invoice_url": "http://www.bigbasket.com/co/MBFVO-26153497-280417/order-payment-detail/?sec_tok=Lkf2W4Kob3JkZXJfaWS1TUJGVk8tMjYxNTM0OTctMjgwNDE3qW1lbWJlcl9pZM4ASoeo",
  "order_id": 26153497,
  "items": [
    {
      "line_items": [
        {
          "sku": 40033815,
          "saving": 0.0,
          "promo_info": {
            
          },
          "dis_val": "",
          "mrp": 116.0,
          "p_img_url": "http://www.bigbasket.com/media/uploads/p/mm/40033815_4-fresho-apple-fuji.jpg",
          "gift_msg": "",
          "p_brand": "Fresho",
          "sku_type": "standard",
          "pack_desc": "",
          "total_q": 1.0,
          "w": "4 pcs",
          "sale_price": 116.0,
          "pc_n": "Apples, Pears, Plums & Peaches",
          "tlc_n": "Fruits & Vegetables",
          "p_applied_type": 4,
          "p_desc": "Apple - Fuji",
          "is_express": false
        },......
      ],
      "tlc_name": "Fruits & Vegetables",
      "tlc_total": 281.9,
      "tlc_num_items": 3
    },.....
  ],
  "order_details": {
    "food_value": 0,
    "total_items": 10,
    "delivery_charges": 0.0,
    "total_savings": 83.85,
    "vat_info": 100.95,
    "payment_method": "FreeCharge Wallet",
    "order_status": "Complete",
    "total": 1079.0,
    "sub_total": 1079.05
  },
  "member_details": {
    "residential_complex": "IYENGAR ARCADE",
    "mobile": "9738749877",
    "city": "Bangalore",
    "name": "Sagar Kumar H N",
    "area": "6th Block,  HMT Layout, Vidyaranyapura",
    "landmark": "Durga Parmeshwari Temple",
    "address1": "#952, Flat No. 402",
    "address2": "",
    "zipcode": 560097
  },
  "order_modifications": [
    
  ],
  "comments": "",
  "base_img_url": "",
  "slot_info": {
    "date": "Sat 29 Apr 2017",
    "time": "05:00 pm - 07:30 pm"
  },
  "flags": 12,
  "credit_details": [
    {
      "credit_value": "200.00",
      "type": "evoucher",
      "mesg": "Cashback voucher  \"BBFRCH500\" applied."
    }
  ],
  "fulfillment_info": {
    "tc2": "",
    "display_name": "Standard Delivery",
    "fulfillment_id": 1,
    "icon_url": null,
    "fulfilled_by_info_page": "",
    "tc1": "",
    "type": "normal",
    "fulfilled_by": "Sold & fulfilled by Bigbasket"
  },
  "invoice_number": "MBFVI-26116138-280417",
  "order_number": "MBFVO-26153497-280417"
}
```