## promo/category/list/ API

|Info|Description|
|----|-----------|
|url|/mapi/(version)/promo/category/list/|
|method|GET|
|authentication required|No|

### Response Parameters

 * ```promo_categories``` - JSON Array 

### Sample Response

```

"promo_categories": [
      {
        "promos": [
          {
            "promo_desc_line1": "Free Nandini GoodLife Toned ",
            "promo_desc_line2": "Milk 500 ml",
            "promo_type": "min_order_free_product",
            "promo_id": 131192,
            "promo_name": "Free Nandini GoodLife Toned Milk 500ml ",
            "icon": "http://www.bigbasket.com/media/uploads/promo_images/promo/large_logo/242671_4-nandini-goodlife-toned-milk_9517.jpg"
          },
          {
            "promo_desc_line1": "Buy 2 bb Royal Green Tea",
            "promo_desc_line2": "At Rs.99/-",
            "promo_type": "customized_combo",
            "promo_id": 137309,
            "promo_name": "Special Offer on bb Royal Green Tea",
            "icon": "http://www.bigbasket.com/media/uploads/promo_images/promo/large_logo/40092351_8-bb-royal-green-tea_10167.jpg"
          },.....
],
        "desc": "Enjoy your May Shopping with Great Offers from bigbasket",
        "id": 24,
        "name": "Magical May Offers!",
        "icon": "http://www.bigbasket.com/media/uploads/promo_images/promo_category/large_logo/Magical.jpg"
      },....
```