|Info|Description|
|----|-----------|
|url|/mapi/(version)/cart/|
|method|GET|
|authentication required|No|

### Response Parameters
 * ```fulfillment_infos``` - JSON Array
 * ```c_summary``` - JSON Object
 * ```annotation_info``` - JSON Array
 * ```c_items``` - JSON Object

### Sample Response

```
"response": {
  "fulfillment_infos": [],
  "c_summary": {
    "savings": 0.0,
    "total": 23.0,
    "num_items": 1
  },
  "annotation_info": [],
  "c_items": {
    "base_img_url": "",
    "items": [
      {
        "line_items": [
          {
            "sku": 242671,
            "saving": 0.0,
            "promo_info": {
              
            },
            "dis_val": "",
            "mrp": 23.0,
            "p_img_url": "https://www.bigbasket.com/media/uploads/p/mm/242671_4-nandini-goodlife-toned-milk.jpg",
            "gift_msg": "",
            "p_brand": "Nandini GoodLife",
            "sku_type": "standard",
            "pack_desc": "Pouch",
            "fulfillment_id": "",
            "total_q": 1.0,
            "w": "500 ml",
            "sale_price": 23.0,
            "pc_n": "Milk",
            "tlc_n": "Bread Dairy & Eggs",
            "p_applied_type": 4,
            "annotation_id": "",
            "store_availability": [
              {
                "tab_type": "standard",
                "pstat": "A",
                "availability_info_id": "1.1",
                "store_id": "1"
              },....
              }
            ],
            "p_desc": "Toned Milk",
            "is_express": false
          }
        ],
        "tlc_name": "Bread Dairy & Eggs",
        "tlc_total": 23.0,
        "tlc_num_items": 1
      }
    ]
  }
}
```