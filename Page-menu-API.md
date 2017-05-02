|Info|Description|
|----|-----------|
|url|/mapi/(version)/page/menu|
|method|GET|
|authentication required|No|

### Response Parameters
 * ```section info``` - JSON Array
 * ```menu data``` - JSON Array
```
[{"display_name": <string>, "value": <string>},...]
```
 * ```sorted_on``` - String
 * ```filter_opts``` - JSON Array
```
"sub_menu": {
        "11": [
          {
            "description": null,
            "title": "Discounts",
            "type": 1,
            "destination": {
              "dest_type": "discount",
              "dest_slug": ""
            },
            "item_type": null,
            "show_criteria": "all",
            "id": "si_discounts"
          },
          {
            "description": null,
            "title": "Promotions",
            "type": 1,
            "destination": {
              "dest_type": "promo_list",
              "dest_slug": ""
            },
            "item_type": null,
            "show_criteria": "all",
            "id": "si_promotions"
          },
          {
            "description": null,
            "title": "Bundle Packs",
            "type": 1,
            "destination": {
              "dest_type": "product_list",
              "dest_slug": "bundle-pack"
            },
            "item_type": null,
            "show_criteria": "all",
            "id": "si_bundle_packs"
          }
        ]....,```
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