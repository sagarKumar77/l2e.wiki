|Info|Description|
|----|-----------|
|url|/mapi/(version)/page/discount/|
|method|GET|
|authentication required|No|

### Response Parameters
 * ```c_summary``` - JSON Object (Existing section object)
 * ```bin_section_info``` - JSON Array
 * ```category_section_info``` - JSON Array

### Sample Response

```json

"c_summary": {
    "saving": "0.00",
    "total": "0.00",
    "num_items": 0
  },
  "response": {
    "bin_section_info": {
      "base_img_url": "http://www.bigbasket.com/media/uploads/section_item/images/",
      "sections": [
        {
          "items": [
            {
              "image_params": {
                "width": 1400,
                "height": 450
              },
              "destination": {
                "dest_type": "product_list",
                "dest_slug": "type=all-offers&slug=d.5&sorted_on=savinghtl"
              },
              "description": {
                "text": "2527 Products",
                "rendering_id": 112233
              },
              "image_name": "discount_bin_25.jpg"
            },
            ......          ],
          "section_type": "ad_image"
        }
      ],
      "screen_name": "BROWSE BY DISCOUNTS",
      "renderers": {
        "112233": {
          "orientation": 0,
          "ordering": "i,t,d",
          "background_color": "#00000000",
          "text_color": "#FFFFFF",
          "visible": 1,
          "margin": 0,
          "alignment": 2
        }
      }
    },
    "category_section_info": {
      "base_img_url": "http://www.bigbasket.com/media/uploads/section_item/images/",
      "sections": [
        {
          "items": [
            {
              "image_params": {
                "width": 1400,
                "height": 450
              },
              "title": {
                "text": "Household",
                "rendering_id": 112233
              },
              "destination": {
                "dest_type": "product_list",
                "dest_slug": "type=all-offers&slug=c.household&sorted_on=savinghtl"
              },
              "image_name": "household.jpg",
              "description": {
                "text": "4290 Products",
                "rendering_id": 112233
              }
            },
          ],
          "section_type": "ad_image"
        }
      ],
      "screen_name": "BROWSE BY CATEGORIES",
      "renderers": {
        "112233": {
          "orientation": 0,
          "ordering": "i,t,d",
          "background_color": "#00000000",
          "text_color": "#FFFFFF",
          "visible": 1,
          "margin": 0,
          "alignment": 2
        }
      }
    }
  }
}

```
  