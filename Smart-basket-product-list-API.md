## product/group API 

|Info|Description|
|----|-----------|
|url|/mapi/(version)/product/group|
|method|GET|
|authentication required|Yes|

### Response Parameters
 * ```cart_info``` - JSON Object
 * ```tab_info``` - JSON Array

### Sample Response
```
"cart_info": {
      "10000804": 1,
      "10000444": 3,
      "10000102": 2,
      "10000148": 2,
      ....
    },
    "tab_info": [
      {
        "tab_type": "all",
        "tab_name": "All",
        "group": [
          {
            "description": "Products you bought and may run out of soon",
            "title": "What You Need Today",
            "products": [
              
            ],
            "mode": "A",
            "internal_name": "now_",
            "additional_query": "children=1&slug_type=mem.sb",
            "product_ids": [
              "20000911",
              "20000917",
              "10000141",
              "10000269",....
              ].....
         }......
      ]....
```

