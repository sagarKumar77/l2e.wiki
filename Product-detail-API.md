|Info|Description|
|----|-----------|
|url|/mapi/(version)/product/detail|
|method|GET|
|authentication required|No|

### Request Parameters
 * ```prod_id``` - String

### Response Parameters
 * ```product``` - JSON Object
 * ```cart_info``` - JSON Object

### Sample Response

```

"product": {
    "pop_rank": 0,
    "all_prods": [
      {
        "pop_rank": 0,
        "gift_msg": "",
        "is_new": false,
        "pack_desc": "Pouch",
        "p_type": "veg",
        "combo_skus": [
          
        ],
        "attrs": {
          
        },
        "brand_slug": "aashirvaad",
        "p_img_urls": [
          "https://www.bigbasket.com/media/uploads/p/m/30006887_2-aashirvaad-atta-whole-wheat.jpg"
        ],
        "p_tag": [
          {
            "header": "FOOD TYPE",
            "values": [
              {
                "Veg": {
                  "dest_type": "product_list",
                  "dest_slug": "type=ts&slug=161"
                }
              }
            ],
            "type": 1
          }
        ],
        "store_availability": [
          {
            "tab_type": "express",
            "pstat": "A",
            "availability_info_id": "32.57",
            "store_id": "32"
          },.....
        "sku": 30006887,
        "p_img_url": "https://www.bigbasket.com/media/uploads/p/m/30006887_2-aashirvaad-atta-whole-wheat.jpg",
        "es_percent": 0,
        "tlc_s": "grocery-staples",
        "offer_score": 0,
        "dis_val": "",
        "display_order": 0,
        "sp": "50.00",
        "mrp": "50.00",
        "p_brand": "Aashirvaad",
        "store_ids": [],
        "dis_t": "A",
        "l_img_url": [
          "https://www.bigbasket.com/media/uploads/p/l/30006887_2-aashirvaad-atta-whole-wheat.jpg"
        ],
        "es_amt": 0,
        "w": "1 kg",
        "pc_n": "Wheat Atta",
        "tlc_n": "Grocery & Staples",
        "p_promo_info": {
          
        },
        "p_desc": "Atta - Whole Wheat",
        "additional_infos": [
          {
            "content": "Aashirvaad Whole Wheat Flour is finished from the best accepted ingredients that help recover digestion and offer good number of well nutrients to the body. Aashirvaad Whole Grain Atta does not hold any extra preservatives or flavours. 100% full Wheat Chapati Flour and no Maida added.",
            "title": "About"
          },
          {
            "content": "\n(per 200 g)\nCalories 678 \nTotal Fat 4 g \nSaturated 1 g \nPolyunsaturated 0 g \nMonounsaturated 0 g \nTrans 0 g \nCholesterol 0 mg\nSodium 10 mg\nPotassium 0 mg\nTotal Carbs 145 g\nDietary Fiber 24 g\nSugars 1 g\nProtein 27 g",
            "title": "NUTRITIONAL FACTS\n"
          }
        ]
      },.....
```
