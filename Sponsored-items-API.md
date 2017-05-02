|Info|Description|
|----|-----------|
|url|/mapi/(version)/sponsored-items/|
|method|GET|
|authentication required|No|

### Request Parameters:
* ```type``` - String
* ```slug``` - String
* ```tab_type``` - JSON Array of Strings
* ```sorted_on``` - String (Optional)
* ```filter_on``` - JSON Array (Optional)
```
[{"filter_slug":<string>, "values": <JSON Array of Strings>},...]
```

### Response Parameters:
In addition to the [get-dynamic-page API](https://github.com/BigBasket/BigBasket/wiki/Mobile-App-v2.0.0-API-spec#get-dynamic-page) response, two additional parameters will be there.
`page_start` - Number of visible window screens after which the **FIRST** sponsored product item should be displayed 
`page_offset` - Number of products' offset for displaying **2nd** and subsequent sponsored products

### Sample Response
```
    {  
    "status":0,
    "message":"success",
    "response":{  
        "section_info":{  
            "analytics_attr":{  
                "15508":{  
                    "slide_id":"15508",
                    "pos":"1"
                },
                "15509":{  
                    "slide_id":"15509",
                    "pos":"2"
                },
                "15505":{  
                    "slide_id":"15505",
                    "pos":"0"
                }
            },
            "base_img_url":"http://dev1.bigbasket.com/media/uploads/section_item/test/images/",
            "sections":[  
                {  
                    "items":[  
                        {  
                            "description":{  
                                "text":null
                            },
                            "campaign":"camp_15505",
                            "title":{  
                                "text":null
                            },
                            "image":null,
                            "destination":{  
                                "dest_type":"discount",
                                "dest_slug":""
                            },
                            "image_name":"sweetschocolates_1.png",
                            "image_params":{  
                                "width":1400,
                                "height":450
                            },
                            "id":"15505"
                        }
                    ],
                    "section_type":"banner"
                },
                {  
                    "items":[  
                        {  
                            "description":{  
                                "text":null
                            },
                            "campaign":"camp_15508",
                            "title":{  
                                "text":null
                            },
                            "image":null,
                            "destination":{  
                                "dest_type":"product_list",
                                "dest_slug":"type=pc&slug=pet-care"
                            },
                            "image_name":"pet_store_1400x650_1.jpg",
                            "image_params":{  
                                "width":1400,
                                "height":450
                            },
                            "id":"15508"
                        }
                    ],
                    "section_type":"banner"
                },
                {  
                    "items":[  
                        {  
                            "description":{  
                                "text":null
                            },
                            "campaign":"camp_15509",
                            "title":{  
                                "text":null
                            },
                            "image":null,
                            "destination":{  
                                "dest_type":"product_list",
                                "dest_slug":"type=pc&slug=plasticware"
                            },
                            "image_name":"plasticware_1400x650.jpg",
                            "image_params":{  
                                "width":1400,
                                "height":450
                            },
                            "id":"15509"
                        }
                    ],
                    "section_type":"banner"
                }
            ],
            "renderers":{  

            }
        },
        "page_start":1,
        "page_offset":8,
        "cache_duration":0
    }
 }
```