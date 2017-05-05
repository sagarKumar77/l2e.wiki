## promo/category/list/ API

|Info|Description|
|----|-----------|
|url|/mapi/(version)/promo/category/list/|
|method|GET|
|authentication required|No|

### Response Parameters

 * ```promo_categories``` - JSON Array 

### Sample Response

```json

{
  "status": 0,
  "message": "success",
  "response": {
    "promo_categories": [
      {
        "promos": [
          {
            "promo_desc_line1": "Buy 1 Mamy Poko Pants Diapers & Get 20% Off",
            "promo_desc_line2": "Buy 2 Get additional 5% Off.",
            "promo_type": "customized_combo",
            "promo_id": 141561,
            "promo_name": " Offer on Mamy Poko Pants Style Diapers ",
            "icon": "http://www.bigbasket.com/media/uploads/promo_images/promo/large_logo/40058754_2-mamy-poko-pants-style-diapers-medium_10524.jpg"
          },
          {
            "promo_desc_line1": "Buy any Butter/Cheese/Jam or any Egg",
            "promo_desc_line2": "Fresho Bread at Rs. 15",
            "promo_type": "discount_price",
            "promo_id": 142261,
            "promo_name": "Fresho Bread at Rs.15/-",
            "icon": "http://www.bigbasket.com/media/uploads/promo_images/promo/large_logo/40013625_2-fresho-bread-brown-chemical-free_10601.jpg"
          },...
        ],...
  }
}