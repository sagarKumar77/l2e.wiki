|Info|Description|
|----|-----------|
|url|/mapi/(version)/page/menu|
|method|GET|
|authentication required|No|

### Response Parameters
 * ```section info``` - JSON Array
 * ```menu data``` - JSON Array
```

### Sample Response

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
        ]....,
```