|Info|Description|
|----|-----------|
|url|/mapi/(version)/product/summary|
|method|GET|
|authentication required|Yes|


### Sample Response

```json
{
  "status": 0,
  "message": "success",
  "response": [
    {
      "pop_rank": 0,
      "all_prods": [
        {
          "pop_rank": 0,
          "is_new": false,
          "pack_desc": "",
          "p_type": "",
          "attrs": {
            
          },
          "store_availability": [
            {
              "tab_type": "express",
              "pstat": "A",
              "availability_info_id": "32.57",
              "store_id": "32"
            },
            {
              "tab_type": "standard",
              "pstat": "A",
              "availability_info_id": "1.1",
              "store_id": "1"
            },...
          ],
          "sku": 40033815,
          "dis_t": "A",
          "bby_lod": "6 days ago",
          "tlc_s": "fruits-vegetables",
          "p_img_url": "http://www.bigbasket.com/media/uploads/p/s/40033815_4-fresho-apple-fuji.jpg",
          "p_brand": "Fresho",
          "store_ids": [
            
          ],
          "es_percent": 0,
          "tlc_n": "Fruits & Vegetables",
          "p_promo_info": {
            
          },
          "gift_msg": "",
          "combo_skus": [
            
          ],
          "offer_score": 0,
          "dis_val": "",
          "display_order": 0,
          "sp": "116.00",
          "mrp": "116.00",
          "es_amt": 0,
          "w": "4 pcs",
          "pc_n": "Apples, Pears, Plums & Peaches",
          "p_desc": "Apple - Fuji"
        },...
  ]
}

```