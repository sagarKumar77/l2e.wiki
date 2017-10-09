**URI:** GET - /mapi/version/order/set-current-address/

**New parameter:**
* main_title: Contains heading for the pop up screen. Ex: Availability check

Everything is same except the new parameter - "main_title"

**Response:**
    
    {
	"status": 0,
    "main_title": "Availability check",
	"message": "success",
	"response": {
		"msg": "Product prices, availability, vouchers and promos are city specific and may change accordingly.\nReview your basket to check the updated Basket.\nDismiss if you wish to continue to shop from Bangalore",
		"qc_validation_errors_data": [{
			"reason": "Not Available",
			"product": {
				"pop_rank": 0,
				"pack_desc": "",
				"pstat": "O",
				"attrs": {},
				"combo_skus": [],
				"sku": 40055536,
				"p_img_url": "http://qas15.bigbasket.com/media/uploads/p/ml/40055536_3-fresho-signature-english-vanilla-short-bread.jpg",
				"es_percent": 0,
				"tlc_s": "bread-dairy-eggs",
				"offer_score": 0,
				"dis_val": "25",
				"sale_info": {},
				"display_order": 0,
				"sp": "111.75",
				"mrp": "149.00",
				"p_brand": "Fresho Signature",
				"dis_t": "P",
				"es_amt": 0,
				"w": "150 gm",
				"pc_n": "Muffins, Cookies & Rusk",
				"tlc_n": "Bread Dairy & Eggs",
				"p_desc": "English - Vanilla Short Bread"
			},
			"original_q": "0.00",
			"reserved_q": "0.00"
		}],
		"has_qc_errors": true,
		"title": "Changing city from Bangalore to Noida”}
    }

**URI:** POST - /mapi/version/set-current-address/
**No change**

Update po:
**No change**

**URI:** GET - /mapi/version/order/gift-products/

**Response:**
       
    {
	    "status": 0,
	    "message": "success",
	    "response": {
		"pd_imgs": ["https://img1", "https://img2"]
	     }
    }    

**URI:** POST - /mapi/version/order/gift-products/

Post parameters(json):
"{"rec_name": "raj", "sender_name": "raj", "msg": "Happy birthday"}"

**Response:**
    
    {
        "status": 0,
        "message": "success",
        "response": {}
    }    

**URI:** POST /mapi/version/order/shipment/

**Note:** Payment types structure is changed, everything else is same.

**Response:**
    
    {
	"status": 0,
	"message": "success",
	"response": {
		"credit_details": [{
			"credit_value": "-138.90",
			"type": "credit",
			"mesg": "Credit availed from bigbasket Wallet"
		}],
		"payment_types": {
			"pm_default": {
				"category": "Default payment method",
				"items": [{
					"display_name": "Mobikwik Wallet",
					"offer_msg": "",
					"value": "mobikwik_wallet",
					"is_selected": false
				}]
			},
			"pm_offers": {
				"category": "Payment methods with offers",
				"items": [{
					"display_name": "Mobikwik Wallet",
					"offer_msg": "",
					"value": "mobikwik_wallet",
					"is_selected": false
				}, {
					"display_name": "Paytm",
					"offer_msg": "",
					"value": "paytm_wallet",
					"is_selected": false
				}]
			},
			"pm_others": {
				"category": "Other payment methods",
				"items": [{
					"display _name": "Cash On Delivery",
					"offer_msg": "",
					"value": "cod",
					"is_selected": true
				}, {
					"display_name": "Credit Card / Debit Card / Net Banking",
					"offer_msg": "",
					"value": "paytm_pg",
					"is_selected": false
				}]
			}
		},
		"new_flow_url": "http://qas15.bigbasket.com/checkout-flow-update/?source=app",
		"delivery_token": "0",
		"order_details": {
			"total_items": "1",
			"delivery_charge": 30.0,
			"total_saving": "0",
			"sub_total": 264.0,
			"final_total": 155.0
		},
		"wallet_option": {
			"msg": "Use wallet amount for payment",
			"state": "on",
			"balance": "138.90"
		},
		"vouchers": [{
			"code": "BBMYN2",
			"t_c": "",
			"can_apply": true,
			"validity": "This coupon expires on December 31, 2017",
			"message": "eVoucher can be applied to this order right away",
			"customer_desc": "get 15 % off normal voucher"
		}]
	    }
    }    
    

**Vouchers: Apply and remove voucher api's are same.**

**URI:** POST /mapi/version/order/create/

**Post parameters:**
p_order_id=35702519&payment_method=payu&wallet=0&default_pm=true

**New parameter:**
* default_pm: If true, selected payment method would be set as default payment method for the user.


