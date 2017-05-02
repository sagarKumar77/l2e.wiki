|Info|Description|
|----|-----------|
|url|/mapi/(version)/autosearch|
|method|GET|
|authentication required|No|

### Request Parameters
 * ```term``` - String
 * ```city_id``` - String
 * ```slug``` - String
 * ```type``` - String 

### Sample Response

```
"response": {
    "tc": {
      "query": "appl",
      "analytics_scope": "pc.apples-pears-plums-peaches,pc.cakes,speciality",
      "rs": [
        {
          "t": "apple"
        },
        {
          "t": "apple",
          "f": {
            "dn": "Apples, Pears, Plums & Peaches",
            "v": "[{\"filter_slug\":\"categories\",\"values\":[\"1345\"]}]"
          },
          "scope": "pc.apples-pears-plums-peaches"
        },
        {
          "t": "apple",
          "f": {
            "dn": "Cakes",
            "v": "[{\"filter_slug\":\"categories\",\"values\":[\"592\"]}]"
          },
          "scope": "pc.cakes"
        },
        {
          "t": "apple",
          "f": {
            "dn": "Neighbourhood Stores",
            "v": "[{\"filter_slug\":\"speciality_store\",\"values\":[]}]"
          },
          "scope": "speciality"
        },
        {
          "t": "apples"
        },
        {
          "t": "apples"
        },
        {
          "t": "apple cider vinegar"
        }
      ],
      "categories_url": [
        "/pc/fruits-vegetables/fresh-fruits/apples-pears-plums-peaches/",
        "/cl/fruits-vegetables/",
        "/pc/imported-gourmet/oil-vinegar/cider-vinegar/",
        "/pc/bread-dairy-eggs/bread-bakery/cakes/",
        "/pc/bread-dairy-eggs/bread-bakery/"
      ],
      "categories": [
        "Apples, Pears, Plums & Peaches",
        "Fruits & <br/> Vegetables",
        "Cider Vinegar",
        "Cakes",
        "Bread & Bakery"
      ],
      "top_search": [
        
      ],
      "suggest_term": [
        
      ]
    }
  }
```