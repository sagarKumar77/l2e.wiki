|Info|Description|
|----|-----------|
|url|/mapi/(version)/store-list|
|method|GET|
|authentication required|No|

### Request Parameters
 * ```referrer``` - String
 * ```category``` - String

### Response Parameters
 * ```c_summary``` - JSON Object
 * ```header_sel``` - integer
 * ```base_img_url``` - String
 * ```stores``` - JSON Array
 * ```header_section``` - JSON Object

### Sample Response

```
{
  "status": 0,
  "message": "success",
  "c_summary": {
    "saving": "0.00",
    "total": "0.00",
    "num_items": 0
  },
  "response": {
    "header_sel": 2,
    "base_img_url": "http://www.bigbasket.com/media/",
    "stores": [
      {
        "delivery_time": "In 90 minutes",
        "name": "Blooms & Bouquets,Yelhanka",
        "destination": {
          "dest_type": "product_list",
          "dest_slug": "type=sps&slug=flowers&store_slug=blooms-bouquetsyelhanka"
        },
        "image_name": "uploads/speciality_store/logo3966Blooms&bouquetsLogoBLR65656.jpg",
        "location": "Bangalore",
        "op_time": "Store Timing: 08.00 AM To 09.00 PM"
      }
    ],
    "header_section": {
      "items": [
        {
          "destination": {
            "dest_type": "sp_store_list",
            "dest_slug": "meat-fish"
          },
          "title": {
            "text": "Meat & Fish"
          }
        },
        {
          "destination": {
            "dest_type": "sp_store_list",
            "dest_slug": "sweets-savouries"
          },
          "title": {
            "text": "Sweets & Savouries"
          }
        },...
       }
      ],
      "section_type": "menu"
    }
  }
}
```