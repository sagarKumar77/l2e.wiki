|Info|Description|
|----|-----------|
|url|/mapi/(version)/product/list/|
|method|GET|
|authentication required|No|

### Request Parameters
 * ```type``` - String
 * ```slug``` - String
 * ```tab_type``` - JSON Array of Strings
 * ```sorted_on``` - String (Optional)
 * ```filter_on``` - JSON Array (Optional)
```
[{"filter_slug":<string>, "values": <JSON Array of Strings>},...]
```

### Response Parameters
 * ```header_section``` - JSON Object (Existing section object)
 * ```sort_opts``` - JSON Array
```
[{"display_name": <string>, "value": <string>},...]
```
 * ```sorted_on``` - String
 * ```filter_opts``` - JSON Array
```
[{
    "filter_name": <string>
    "filter_slug": <string>
    "values": [
                  {
                    "display_name": <string>,
                    "filter_value_slug": <string>
                  },....
              ],...
},...]
```
 * ```filtered_on``` - JSON Array
```
[{"filter_slug":<string>, "values": <JSON Array of Strings>},...]
```
 * ```tab_info``` - JSON Array
```
[
   {
        "tab_name": <string>,
        "tab_type": <string>,
        "product_info": {
             "p_count": <integer>,
             "page": <integer>,
             "tot_pages": <integer>,
             "products": <Existing JSON array of products without "no_items_in_cart" key>,
        }
   }
]
```
For all the ```tab_info``` elements, where ```page``` is ```-1``` the client should trigger a request to ```product-next-page``` API to download the products for them.

 * ```base_img_url``` - String
 * ```content_section``` - JSON Object (Existing section & renderer object, aka section_info object)
 * ```cart_info``` - JSON object
```
{'<string>': <integer>,...}
```
 * ```header_sel``` - Integer, specifies the index to be selected by default in the ```header_section``` when displaying the dropdown

 * ```screen_name``` - String
 * ```category_index``` - integer
 * ```categories``` - JSON Array
```
[
  {
        "count": <integer>,
        "destination": {
             "dest_type": <string>,
             "dest_slug": <string>,
            },
         "navigation": <string>,
         "title": <string>,
  }...
]
```

### Sample Response

```json

{
  "status": 0,
  "message": "success",
  "response": {
    "base_img_url": "https://www.bigbasket.com/media/uploads/p/mm/",
    "cart_info": {
      
    },
    "tab_info": [
      {
        "filtered_on": [
          
        ],
        "category_index": -1,
        "tab_name": "Grocery & Staples",
        "tab_info": [
          
        ],
        "tab_type": "all",
        "sort_opts": [
          {
            "display_name": "Popularity",
            "value": "popularity"
          },
          {
            "display_name": "Price - Low to High",
            "value": "pricelth"
          },...
        ],
        "categories": [
          {
            "destination": {
              "dest_type": "menu",
              "dest_slug": "shop_by_category/grocery-staples/"
            },
            "navigation": "menu",
            "title": "CHANGE CATEGORY"
          },
          {
            "count": 112,
            "url": "/pc/grocery-staples/dals-pulses/",
            "destination": {
              "dest_type": "product_list",
              "dest_slug": "type=pc&slug=dals-pulses"
            },
            "title": "Dals & Pulses",
            "navigation": "new_screen"
          },...
        ],
        "header_sel": 0,
        "screen_name": "Grocery & Staples",
        "sorted_on": "popularity",
        "filter_opts": [
          {
            "single_choice": false,
            "filter_slug": "brand",
            "values": [
              {
                "display_name": " The Solas",
                "filter_value_slug": "the-solas"
              },
              {
                "display_name": "18 Herbs",
                "filter_value_slug": "18-herbs"
              },...
            ],
            "filter_name": "Brand"
          },
          {
            "single_choice": false,
            "filter_slug": "price",
            "values": [
              {
                "count": 75,
                "display_name": "Less than Rs 20",
                "filter_value_slug": 1
              },
              {
                "count": 822,
                "display_name": "Rs 21 to Rs 50",
                "filter_value_slug": 2
              },...
            ],
            "filter_name": "Price"
          },
          {
            "single_choice": false,
            "filter_slug": "discount",
            "values": [
              {
                "count": 303,
                "display_name": "Upto 5%",
                "filter_value_slug": "1"
              },
              {
                "count": 270,
                "display_name": "5% - 10%",
                "filter_value_slug": "2"
              },...
            ],
            "filter_name": "Discount"
          }
        ],
        "product_info": {
          "tot_pages": 28,
          "p_count": 550,
          "products": [
            {
              "pop_rank": 0,
              "all_prods": [
                {
                  "pop_rank": 0,
                  "gift_msg": "",
                  "is_new": false,
                  "pack_desc": "Pouch",
                  "p_type": "",
                  "combo_skus": [
                    
                  ],
                  "attrs": {
                    
                  },
                  "store_availability": [
                    {
                      "tab_type": "express",
                      "pstat": "A",
                      "availability_info_id": "32.57",
                      "store_id": "32"
                    },...
                  ],
                  "sku": 40019396,
                  "p_img_url": "40019396_3-bb-popular-sugar.jpg",
                  "es_percent": 0,
                  "tlc_s": "grocery-staples",
                  "offer_score": 0,
                  "dis_val": "9.61",
                  "display_order": 0,
                  "sp": "47.00",
                  "mrp": "52.00",
                  "p_brand": "bb Popular",
                  "store_ids": [
                    
                  ],
                  "dis_t": "P",
                  "es_amt": 0,
                  "w": "1 kg",
                  "pc_n": "Sugar",
                  "tlc_n": "Grocery & Staples",
                  "p_promo_info": {
                    
                  },
                  "p_desc": "Sugar"
                },...
          ],
          "page": 1
        }
      }
    ],
    "screen_name": "bigbasket",
    "analytics_attrs": {
      "ScreenURL": "/cl/grocery-staples/",
      "ScreenType": "cat1",
      "ScreenTypeID": 381
    }
  }
}

```

## Product List Next Page API

|Info|Description|
|----|-----------|
|url|/mapi/(version)/product/list/next|
|method|GET|

### Request Parameters
 * ```type``` - String
 * ```slug``` - String
 * ```tab_type``` - JSON Array of Strings
 * ```sorted_on``` - String (Optional)
 * ```filter_on``` - JSON Array (Optional)
 * ```page``` - Integer
```
[{"filter_slug":<string>, "values": <JSON Array of Strings>},...]
```

### Response Parameters

 * ```product_map``` - JSON Object (Where tab_type is the key)
```
{ "<string>" : <Existing JSON array of products without "no_items_in_cart" key>,...}
```