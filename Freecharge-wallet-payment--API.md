|Info|Description|
|----|-----------|
|url|/mapi/(version)/payment/freecharge_wallet/wallet/info|
|method|GET|
|authentication required|Yes|

### Response Parameters
 * ```wallet``` - JSON Object
 * ```more_info``` - JSON Object

### Sample Response
```

{
  "status": 0,
  "message": "success",
  "response": {
    "wallet": {
      "display_name": "FreeCharge",
      "value": "freecharge_wallet",
      "mobile_number": "1111111111"
    },
    "more_info": {
      "description": "When you link your wallet, payment is a one-click process. At checkout, all you have to do is to select the linked wallet and click Place Order & Pay. It\u2019s that simple!",
      "know_more": "",
      "title": "Why Should I Link My Wallet?"
    }
  }
}

```