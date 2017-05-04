|Info|Description|
|----|-----------|
|url|/mapi/(version)/page/home|
|method|GET|
|authentication required|No|

### Response: A JSON object described below

```
{ "status": <integer>,
  "message": <string>,
  "response" : {
           "cache_duration": <integer>,
           "screens": [
               {
                "id": <string>, // mobile screen pk
                "title": <string>, // tab title
                "cache_duration": <integer>, // not used right now
                "data_truncated": <integer>, // 1 or 0
                // When data_truncated = 1, below field will come
                "destination": {"dest_type": <string>, "dest_slug": <string>},
                // Else this field will come
                "section_info": {
                       "base_img_url": <string>,
                       "sections" : [{
                           "section_type": <string>,
                           "title": { "text": <string>,
                                      "rendering_id": <integer> },
                           "description": { "text": <string>,
                                            "rendering_id": <integer> },
                           "rendering_id": <integer>,
                           "show_criteria": <string>, // member, visitor or all
                           "random_banner": <bool>, // only for banner section
                           "behaviour": <integer>, //(0,1,2) (default, inline, horizontal) only used for menu
                           "more": {
                                   "title": { "text": <string>,
                                              "rendering_id": <integer> },
                                   "description": { "text": <string>,
                                                    "rendering_id": <integer> } ,
                                   "image": <string>,
                                   "destination": {
                                         "dest_type": <string>, // Can be inline
                                         "dest_slug": <string>,
                                         "version": <string>},
                                     },
                                   "rendering_id": <integer> 
                           }
                           // Either this,
                           "product_items": [{
                               "products": [<full product objects>,...], // Nullable
                               "additional_ids": [<integer>,...], // Nullable (Either this, or "products" will come)
                               "additional_query": <string>,
                               "ttl": <integer>,
                               "title": <string>, // Nullable
                               "more": <same as more-object described above> // Nullable
                           }],
                           // OR this will come
                           "items": [{
                                 "id": <string>,
                                 "campaign": <string>, // used to analytics only
                                 "title": { "text": <string>,
                                            "rendering_id": <integer> },
                                 "description": { "text": <string>,
                                                  "rendering_id": <integer> } ,
                                 "image": <string>, // full image url
                                 "image_name": <string>, // partial image url 
                                 "image_params": {"width": <integer>, "height": <integer>}
                                 "is_new": <bool>, // used for menu only
                                 "behaviour": <integer> // used for menu only
                                 "show_criteria": <String>,
                                 "destination": {
                                       "dest_type": <string>,
                                       "dest_slug": <string>,
                                       "version": <string>}, …
                                 },
                                 "rendering_id": <integer>,
                                 "sub_items": [{<Each object has same structure as item object>},...]
                               },...]
                        },...], // End of sections 
                        "renderers": {
                                       <rendering_id>: {
                                           "text_color": <string>,
                                           "background_color": <string>,
                                           "padding": <integer>,
                                           "margin": <integer>,
                                           "alignment": <integer>,
                                           "visible": <bool>,
                                           "orientation": <integer>,
                                           "ordering": <string>,
                                           "num_grid_rows": <integer>,
                                           "text_style": <integer>,
                                           "style": <string>, // Will be either ```null``` or, ```top-border```,
                                           "disclosure": <string>, // Will be either ```null``` or ```dark```/```light```.
                                   },  // End of renderers
                        "analytics_attr": {
                                   <section-item-id>: {
                                           <string>: <string>,...
                                          },...
                                   }, // End of analytics_attr
             },.... // End of section_info
             {
                "id": <string>,
                "title": <string>,
                "cache_duration": <integer>,
                "data_truncated": <integer>, // 1 or 0
                // When data_truncated = 1, below field will come
                "destination": {"dest_type": <string>, "dest_slug": <string>},
                // Else this field will come
                "section_info": null
             }
           ] // End of screens
       }
}
```

### Sample Response

```json
{
    "status": 0,
    "message": "success",
    "response": {
        "cache_duration": 20,
        "screens": [
            {
                "id": 1,
                "title": "Home",
                "cache_duration": -1,
                "data_truncated": 0,
                "section_info": {
                    "analytics_attr": null,
                    "base_img_url": "https://www.bigbasket.com/media/uploads/section_item/images/",
                    "sections": [
                        {
                            "items": [
                                {
                                    "description": {
                                        "text": null
                                    },
                                    "campaign": "Diwali Store",
                                    "image": null,
                                    "image_name": "Diwali_Gift_Store_1400_x_670.jpg",
                                    "is_new": false,
                                    "behaviour": 0,
                                    "show_criteria": "all",
                                    "id": 84194,
                                    "title": {
                                        "text": null
                                    },
                                    "sub_items": null,
                                    "destination": {
                                        "dest_type": "dynamic_page",
                                        "version": null,
                                        "dest_slug": "mobile-diwali-2016"
                                    },
                                    "image_params": {
                                        "width": 1400,
                                        "height": 670
                                    }
                                }
                            ],
                            "title": {
                                "text": null
                            },
                            "section_type": "banner",
                            "description": {
                                "text": null
                            },
                            "random_banner": true
                        },
                        {
                            "show_criteria": "all",
                            "section_type": "badge",
                            "items": [
                                {
                                    "sub_items": null,
                                    "description": {
                                        "text": "Quickly shop from your urgent needs, your regular buys and recommended picks"
                                    },
                                    "title": {
                                        "text": "SMARTBASKET"
                                    },
                                    "image_params": null,
                                    "image": "http://www.bigbasket.com/media/uploads/flatpages/promise/clock-10-Mar-16.png",
                                    "destination": {
                                        "dest_type": "product-group",
                                        "dest_slug": "type=mem.sb"
                                    },
                                    "rendering_id": 1,
                                    "id": 84194,
                                    "image_name": null
                                }
                            ]
                        },...
                        {
                            "product_items": [
                                {
                                    "is_inline": 1,
                                    "title": null,
                                    "products": [
                                        {
                                            "sku": 800198732,
                                            "pack_desc": "",
                                            "tlc_s": "branded-foods",
                                            "dis_val": "",
                                            "p_img_url": "http://www.bigbasket.com/media/uploads/p/mm/800198732_1-laddoos-dussehradassara-special-milk-burfi.jpg",
                                            "store_availability": [
                                                {
                                                    "tab_type": "express",
                                                    "pstat": "A",
                                                    "availability_info_id": "1425.121",
                                                    "store_id": "1425"
                                                },...
                                            ],
                                            "gift_msg": "",
                                            "sp": "472.00",
                                            "mrp": "472.00",
                                            "is_new": false,
                                            "p_brand": "Laddoos",
                                            "dis_t": "A",
                                            "p_type": "veg",
                                            "attrs": {},
                                            "w": "1 kg",
                                            "pc_n": "Other Sweets",
                                            "tlc_n": "Branded Foods",
                                            "store_ids": [
                                                "1425",
                                                "1426",
                                                "1427"
                                            ],
                                            "p_desc": "Dussehra/Dassara Special - Milk Burfi"
                                        },...
                                    ],
                                    "additional_ids": [
                                        10000148,
                                        10000159,
                                        10000201,
                                        40033815
                                    ],
                                    "ttl": 20,
                                    "additional_query": null,
                                    "more": {
                                        "image": null,
                                        "destination": {
                                            "dest_type": "product_list",
                                            "version": null,
                                            "dest_slug": "type=pc&slug=branded-foods"
                                        },
                                        "description": {
                                            "text": null
                                        },
                                        "title": {
                                            "text": "VIEW ALL PRODUCTS"
                                        }
                                    }
                                }
                            ],
                            "show_criteria": "all",
                            "section_type": "product-deck",
                            "description": {
                                "text": "10% off on",
                                "rendering_id": 4
                            },
                            "title": {
                                "text": "You daily needs",
                                "rendering_id": 4
                            }
                        },
                        {
                            "show_criteria": "all",
                            "section_type": "badge",
                            "items": [
                                {
                                    "sub_items": null,
                                    "description": {
                                        "text": "Shop from 5000+ daily essentials."
                                    },
                                    "title": {
                                        "text": "BB EXPRESS DELIVERY"
                                    },
                                    "image_params": null,
                                    "image": "http://www.bigbasket.com/media/uploads/flatpages/promise/leaf-10-Mar-16.png",
                                    "destination": {
                                        "dest_type": "dynamic_page",
                                        "dest_slug": "express-delivery"
                                    },
                                    "rendering_id": 6,
                                    "id": 84194,
                                    "image_name": null
                                }
                            ]
                        },
                        {
                            "show_criteria": "all",
                            "items": [
                                {
                                    "sub_items": null,
                                    "description": null,
                                    "title": null,
                                    "image_params": null,
                                    "image": "http://www.bigbasket.com/media/customPage/355c27b8-a44f-4900-a390-8e82c69b8021/3861a4f7-5911-4562-80fc-ed59345eadef/71ca7daf-eaee-4955-9667-3c758c8ec69f/Paytm-19Oct.jpg",
                                    "destination": {
                                        "dest_type": "dynamic_page",
                                        "dest_slug": "express-delivery"
                                    },
                                    "id": 84194,
                                    "image_name": null
                                },...
                            ],
                            "section_type": "non_product_carousel",
                            "title": {
                                "text": "SHOP MORE AND SAVE MORE",
                                "rendering_id": 7
                            }
                        },...
                    ],
                    "renderers": {
                        "1": {
                            "disclosure": "dark",
                            "orientation": 1,
                            "text_color": "#000000",
                            "padding": 2,
                            "visible": true,
                            "background_color": "#FFFF00",
                            "alignment": 4,
                            "num_grid_rows": 0,
                            "style": null,
                            "text_style": 0,
                            "ordering": "i,t,d",
                            "margin": 4
                        },
                        "2": {
                            "disclosure": null,
                            "orientation": 1,
                            "text_color": "#000000",
                            "padding": 2,
                            "visible": true,
                            "background_color": "#FFFFFF",
                            "alignment": 4,
                            "num_grid_rows": 1,
                            "style": "top-border",
                            "text_style": 0,
                            "ordering": "i,t,d",
                            "margin": 4
                        },...
                    }
                },
                "destination": null
            },
            {
                "id": 2,
                "title": "Offers",
                "cache_duration": 10,
                "data_truncated": 1,
                "section_info": null,
                "destination": {
                    "dest_type": "dynamic_page",
                    "dest_slug": "blr-mobile-home-page"
                }
            }
        ]
    }
}

```
* In case of ERROR:
 * status -> Non-zero status
 * message: A human readable error message. 
 * response: An empty json-object
* In case of SUCCESS:
 * status -> 0
 * message: "success"
 * section_type: String
* In "more" when there"s no-image, then description/title (whichever is present) should be centered vertically. When both description and title are present, the title should be at the top and description should be at the vertical center.
* rendering_type -> Nullable. The only other value, it will have is "in_place" which means it has a toggling behavior.
* orientation -> Integer, can be either 0 (Vertical) or 1 (Horizontal)
* ordering -> String, will have following three values:
 * “t,i,d”: Title-Image-Description (default)
 * “t,d,i": Title-Description-Image
 * “i,t,d”: Image-Title-Description

## Backend Changes
* Add new "choice" in ```client_widget_type``` of ```mobile_app_section``` & call it ```badge```.
* Alter ```mobile_app_renderinginfo``` table to have following new-columns:
 * ```style``` - INTEGER, DEFAULT = 0. 1 = top (Only one value for now).
 * ```default_grid_rows``` - INTEGER, DEFAULT = 2. The number of rows in grid, to show by default in the app.
* Alter ```mobile_app_sectionitem``` to have following column:
 * ```description_type``` - Same as existing ```title_type```.
* Under ```mobile_app_section``` table, extend ```section_items```, to have one more type called ```System generated product-widget```.
 * This will take exact same inputs as the already existing ```System generated product-list```.
 * Instead of ```sections-items```, two new keys, will get returned to app, called:
    * product_ids (Upto 20 product IDs, client should show first "n" available products from this list)
* Create a new table called ```mobile_app_mobilescreentab```:
 * ```screens``` - M2M field to ```mobile_app_mobilescreen``` (Nullable).
 * ```destination_type``` - varchar(255), Nullable
 * ```destination_slug``` - varchar(255), Nullable
 * Constraints:
   * When ```screens``` is not-null, then ```destination_type``` & ```destination_slug```, should be null and vice-versa.
* Alter ```mobile_app_mobilescreenroute``` table and a new table called:
 * ```group``` - FK to ```mobile_app_mobilescreentab```, Nullable.
* Change the implementation of *only* ```GetHomePageView``` to read from ```group``` column of ```mobile_app_mobilescreenroute```, and if that's ```null```, then fallback to the existing ```screen``` value.