|Info|Description|
|----|-----------|
|url|/mapi/(version)/member/wallet/list|
|method|GET|
|authentication required|Yes|

### Request Parameters
 * ```referrer``` - String
 * ```date_from``` - String
 * ```date_to``` - String

### Sample Response

```

{
  "status": 0,
  "message": "success",
  "response": [
    {
      "primary_reason": "Credit for member referral",
      "order_id": null,
      "type": "credit",
      "ending_balance": 292.0,
      "secondary_reason": "Credit created: Amount credited for joining bigbasket by using Harsha Huliyappa's referral. Thank you!",
      "amount": 100.0,
      "starting_balance": 192.0,
      "date": "29-04-2017",
      "order_number": null
    },
    {
      "primary_reason": "Voucher Cashback",
      "order_id": "MBFVO-26153497-280417",
      "type": "credit",
      "ending_balance": 192.0,
      "secondary_reason": "BBFRCH500",
      "amount": 200.0,
      "starting_balance": -8.0,
      "date": "29-04-2017",
      "order_number": 26153497
    },
    {
      "primary_reason": "Order Modification (variable weight)",
      "order_id": "MBFVO-26153497-280417",
      "type": "debit",
      "ending_balance": -8.0,
      "secondary_reason": "Debit due to F&V variable weight: order 26153497",
      "amount": 8.0,
      "starting_balance": 0.0,
      "date": "29-04-2017",
      "order_number": 26153497
    }
  ]
}

```