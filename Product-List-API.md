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