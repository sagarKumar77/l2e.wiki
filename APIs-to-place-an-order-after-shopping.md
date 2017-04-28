## Create Potential Order API

|Info|Description|
|----|-----------|
|url|/mapi/(version)/order/potential/create/|
|method|POST|
|authentication required|Yes|

### Request Parameters
* ```address_id``` - String

### Response Parameters
* ```p_order_id``` - String
* ```has_qc_errors``` - boolean
* ```qc_validation_errors_data``` - JSON Array
```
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