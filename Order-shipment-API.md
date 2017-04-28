|Info|Description|
|----|-----------|
|url|/mapi/(version)/order/shipment/|
|method|POST|
|authentication required|Yes|

### Request Parameters
* ```p_order_id``` - String
* ```shipments``` - JSON Array
```
[
    {
        "shipment_id": <string>,
        "fulfillment_id": <string>,
        "slot_id": <string>,
        "slot_date": <string>
    },
]
```
* ```support_cc``` - String ("yes" if client supports Payu payment, otherwise ```null```)
* ```support_pp``` - String ("yes" if client supports HDFC PayZapp otherwise ```null```)
* ```support_mk``` - String ("yes" if client supports MobiKWik otherwise ```null```)
* ```support_pum``` - String ("yes" if client supports PayUMomey otherwise ```null```)

### Response Parameters
* ```vouchers``` - Json Array
```
[
    {
        "code": <string>,
        "customer_desc": <string>,
        "message": <string>, 
        "validity": <string>,
        "can_apply": <boolean>
    }
]
```
* ```payment_types``` - Json Array
```
[
   {
       "display_name": <string>,
       "value": <string>
   },...
]
```
* ```evoucher_code``` - String (currently applied voucher (if-any))
* ```credit_details``` - Json Array
```
[
   {
       "type": <string>,
       "credit_value": <string>,
       "mesg": <string>
   }
]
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