## promo/category/list/ API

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
 * ```filter_on``` - JSON Array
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

## Product List Next Page API

|Info|Description|
|----|-----------|
|url|/mapi/(version)/product/list/next|
|method|GET|


### Response Parameters

 * ```promo_categories``` - JSON Array 

### Sample Response

```

"promo_categories": [
      {
        "promos": [
          {
            "promo_desc_line1": "Free Nandini GoodLife Toned ",
            "promo_desc_line2": "Milk 500 ml",
            "promo_type": "min_order_free_product",
            "promo_id": 131192,
            "promo_name": "Free Nandini GoodLife Toned Milk 500ml ",
            "icon": "http://www.bigbasket.com/media/uploads/promo_images/promo/large_logo/242671_4-nandini-goodlife-toned-milk_9517.jpg"
          },
          {
            "promo_desc_line1": "Buy 2 bb Royal Green Tea",
            "promo_desc_line2": "At Rs.99/-",
            "promo_type": "customized_combo",
            "promo_id": 137309,
            "promo_name": "Special Offer on bb Royal Green Tea",
            "icon": "http://www.bigbasket.com/media/uploads/promo_images/promo/large_logo/40092351_8-bb-royal-green-tea_10167.jpg"
          },.....
],
        "desc": "Enjoy your May Shopping with Great Offers from bigbasket",
        "id": 24,
        "name": "Magical May Offers!",
        "icon": "http://www.bigbasket.com/media/uploads/promo_images/promo_category/large_logo/Magical.jpg"
      },....
```
