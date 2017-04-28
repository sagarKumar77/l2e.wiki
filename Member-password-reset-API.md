member/password/reset API is called both as get and post request.

|Info|Description|
|----|-----------|
|url|/mapi/(version)/member/password/reset/|
|method|GET|

### Request Parameters
* ```email``` - String


***


|Info|Description|
|----|-----------|
|url|/mapi/(version)/member/password/reset/|
|method|POST|
|authentication required|Yes|

### Request Parameters
* ```otp``` - String
* ```email``` - String
* ```new_password``` - String

[
    {
        "reserved_q": <string>,
        "original_q": <string>,
        "product": <JSON-Object of Product>
    },...
]
```
* ```shipments``` - JSON Array
```
[
    {
        "shipment_id": <string>,
        "count": <integer>, (Total number of products in this shipment)
        "value": <string>, (Total price of products in this shipment)
        "type": <string>,
        "shipment_name": <string>,
        "fulfillment_name": <string>,
        "fulfillment_id": <string>,
        "delivery_charge": <string>,
        "linked_shipments": [
            {
                "sku_list": <Json-array of products>,
                "count": <integer>,
                "total": <string>
            },...
        ]
        "slots": [
            {
                "display": {
                    "date": <string>, (Nullable)
                    "time": <string>
                },
                "slot_id": <string>,
                "available": <boolean>,
                "slot_date": <string>
            },...
        ],
        "help_page": <string> (Nullable)
    },...
]
```
* ```default_actions``` - Json Object
```
{
    <shipment_id> : {
        "action_msg": <string>, (Nullable)
        "view_state": <string>, (Nullable) - Will be either "show", "hidden" or "disabled"
        "action_state": <string>, (Nullable) - Will be either "on" or "off"
    },...
}
```
* ```on_action_trigger``` - Json object
```
{
    <shipment_id>: {
        <shipment_id>: {
            "action_msg": <string>, (Nullable)
            "view_state": <string>, (Nullable) - Will be either "show", "hidden" or "disabled"
            "action_state": <string>, (Nullable) - Will be either "on" or "off"
        },...
    }
}
```
* ```order_details``` - Json object
```
{
    "total_items": <integer>,
    "sub_total": <float>,
    "delivery_charge": <float>,
    "final_total": <float>
}
```



{"status": 0, "message": "Password successfully changed", "response": {}}