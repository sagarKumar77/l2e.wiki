## product/group API 

|Info|Description|
|----|-----------|
|url|/mapi/(version)/product/group|
|method|GET|
|authentication required|Yes|

### Response Parameters
* ```status``` - Integer, 0 means success
* ```message``` - String, when ```status``` is non-zero, this field will have the error-message
* ```response```
 * ```tab_info```- Json Array
```
[
    {
        "tab_name": <string>
        "tab_type": <string>,
        "group": [
            {
                "title": <string>,
                "desc": <string>,
                "additional_query": <string>,
                "product_ids": [<string>,...]
                "additional_query": <string>,
            },...
        ]
    },...
]
```
 * ```selected```- integer
 * ```annotations``` - Json Array
```
[
  {
    "label": <String>,
    "product_ids": Array of <String>,
    "type": <String>
  }
]
```

### Empty Smart basket Response
* ```status``` - Integer, 0 means success
* ```message``` - String, when ```status``` is non-zero, this field will have the error-message
* ```response```
 * ```tab_info```- Json Array
```
[
    {
        "tab_name": <string>
        "tab_type": <string>,
        "group": [
            {
                "title": <string>,
                "desc": <string>,
                "product_ids": [<string>,...]

            },...
        ]
    },...
]
```
 * ```empty_sb_info```- Json object
```
{
    "req_order_count": <integer>,
    "current_order_count": <integer>,
    "formatted_msg": <String>,
    "additional_msg": <String>
}
```

* Sample Response

```

{
    "status": 0,
    "message": "success",
    "response": {
        "selected" : 0,
        "tab_info": [{
            "tab_type": "f&v",
            "tab_name": "FRUITS & VEGETABLES",
            "group": [{
                "products": [{
                    "sku": 800198732,
                    "pack_desc": "",
                    "tlc_s": "branded-foods",
                    "dis_val": "",
                    "p_img_url": "http://www.bigbasket.com/media/uploads/p/mm/800198732_1-laddoos-dussehradassara-special-milk-burfi.jpg",
                    "store_availability": [{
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
                    "store_ids": ["1425", "1426", "1427"],
                    "p_desc": "Dussehra/Dassara Special - Milk Burfi"
                },... 
              ],
                "product_ids": ["10000148", "10000159", "10000201", "40033815"],
                "title": "TOP F&V PRODUCTS"
            }, {
                "products": [],
                "product_ids": ["10000148", "10000159", "10000201", "40033815"],
                "title": "NEW F&V PRODUCTS"
            }]
        }, {
            "tab_type": "meat",
            "tab_name": "MEAT",
            "group": [{
                "products": [],
                "product_ids": ["10000908", "10000900", "40089045", "40089026"],
                "title": "TOP MEAT PRODUCTS"
            }, {
                "products": [],
                "product_ids": ["10000908", "10000900", "40089045", "40089026"],
                "title": "NEW MEAT PRODUCTS"
            }]
        }]
    }
}

```

* Empty basket response:
```
{  
   'tab_info':[  
      {  
         'tab_type':'all',
         'tab_name':'All',
         'group':[  
            {  
               'product_ids':[  
                  "228623",
                  "20000979",
                  "40023469",
                  "264679",
                  "10000431",
                  "266969",
                  "10000404",
                  "10000047"
               ],
               'description':"Description text",
               'title':"Recommendation Products"
            }
         ]
      }
   ],
   'empty_sb_info':{  
      'req_order_count':3,
      'additional_msg':'Test long smart basket message',
      'current_order_count':1,
      'formatted_msg':'%s more orders to reach our exclusive smartbasket'
   }
}

```

