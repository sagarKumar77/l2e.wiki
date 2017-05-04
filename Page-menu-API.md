|Info|Description|
|----|-----------|
|url|/mapi/(version)/page/menu|
|method|GET|
|authentication required|No|

### Response Parameters
 * ```section info``` - JSON Array
 * ```menu data``` - JSON Array

### Sample Response

```

{
  "status": 0,
  "message": "success",
  "response": {
    "section_info": {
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
          },...
        ],...
      },
      "screen_name": "Main Menu",
      "analytics_attr": {
        
      },
      "base_img_url": "http://release.bigbasket.com/media/uploads/section_item/images/",
      "menu_items": [
        {
          "description": null,
          "title": "Home",
          "type": 1,
          "destination": {
            "dest_type": "home",
            "dest_slug": ""
          },
          "item_type": null,
          "show_criteria": "all",
          "id": "si_home"
        },...
      ]
    },
    "menu_data": {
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
          },...
        ]
      },
    "cache_duration": 20
  }
}

```