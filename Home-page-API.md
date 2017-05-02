|Info|Description|
|----|-----------|
|url|/mapi/(version)/page/home|
|method|GET|
|authentication required|No|

### Response Parameters
 * ```screens``` - JSON Array
 * ```sections``` - JSON Array

### Sample Response

```
"screens": [
      {
        "section_info": {
          "analytics_attr": {
            "228165": {
              "slide_id": "228165",
              "pos": "1"
            },......
          ]
"sections": [
            {
              "items": [
                {
                  "description": {
                    "text": null
                  },
                  "campaign": "IPL Snacks Store",
                  "title": {
                    "text": null
                  },
                  "image_params": {
                    "width": 1400,
                    "height": 670
                  },
                  "destination": {
                    "dest_type": "deep_link",
                    "dest_slug": "bigbasket://flat_page/?url=http%3A%2F%2Fwww.bigbasket.com%2Ffp%2Fmobile%2FIPL-snacks-30apr-app%2F"
                  },
                  "id": 233687,
                  "image_name": "Summerstore_IPL-Snacks_App1400x670_25thApril.jpg"
                },
        ]....,
```