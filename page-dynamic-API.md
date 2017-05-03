|Info|Description|
|----------|-----------------|
|url|/mapi/(version)/page/dynamic|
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
            ‘screen_name‘: <string>
            } // End of section_info
       }
}
```
