








## Dynamic Page APIs

### get-dynamic-page

|Info|Description|
|----------|-----------------|
|url|/mapi/v2.0.0/get-dynamic-page/|
|method|GET|
|authentication required|No|
|Request Params|screen (String)|

Response: A JSON object described below

```
{ ‘status’: <integer>,
  ‘message’: <string>,
  ‘response’ : { 
           ‘section_info’: {
               ‘sections’ : [{
                   ‘section_type’: <string>,
                   ‘title’: { ‘text’: <string>,
                              ‘rendering_id’: <integer> },
                   ‘description’: { ‘text’: <string>,
                                          ‘rendering_id’: <integer> },
                   ‘rendering_id’: <integer>,
                   ‘items’: [{
                         ‘id’: <string>,
                         ‘title’: { ‘text’: <string>,
                                    ‘rendering_id’: <integer> },
                         ‘description’: { ‘text’: <string>,
                                                ‘rendering_id’: <integer> } ,
                         ‘image’: <string>,
                         ‘destination’: {
                               ‘dest_type’: <string>,
                               ‘dest_slug’: <string>,
                               ‘version’: <string>}, …
                         },
                         ‘rendering_id’: <integer>,
                         ‘sub_items’: [{<Each object has same structure as item object>},...]
                       },...],
                   ‘more’: {
                           ‘title’: { ‘text’: <string>,
                                      ‘rendering_id’: <integer> },
                           ‘description’: { ‘text’: <string>,
                                                 ‘rendering_id’: <integer> } ,
                           ‘image’: <string>,
                           ‘destination’: {
                                 ‘dest_type’: <string>,
                                 ‘dest_slug’: <string>,
                                 ‘version’: <string>}, …
                             },
                           ‘rendering_id’: <integer>,
                      }
                },...], // End of sections 
            ‘renderers’: {
                   <rendering_id>: {
                        ‘text_color’: <string>,
                        ‘background_color’: <string>,
                        ‘padding’: <integer>,
                        ‘margin’: <integer>,
                        ‘alignment’: <integer>,
                        ‘visible’: <bool>,
                        ‘orientation’: <integer>,
                        ‘ordering’: <string>
                },  // End of renderers
             ‘analytics_attr’: {
                <section-item-id>: {
                        <string>: <string>,...
                       },...
                }, // End of analytics_attr
            } // End of section_info
       }
}
```

* In case of ERROR:
 * status -> Non-zero status
 * message: A human readable error message. 
 * response: An empty json-object
* In case of SUCCESS:
 * status -> 0
 * message: ‘success’
 * section_type: String, can have following values-
  * banner
  * salutation
  * menu
  * product_carousel
  * non_product_carousel
  * ad-image
  * tile
  * info-widget
  * msg
  * grid
* In ‘more’ when there’s no-image, then description/title (whichever is present) should be centered vertically. When both description and title are present, the title should be at the top and description should be at the vertical center.
* rendering_type -> Nullable. The only other value, it will have is ‘in_place’ which means it has a toggling behavior.
* orientation -> Integer, can be either 0 (Vertical) or 1 (Horizontal)
* ordering -> String, will have following three values:
 * “t,i,d”: Title-Image-Description (default)
 * “t,d,i": Title-Description-Image
 * “i,t,d”: Image-Title-Description