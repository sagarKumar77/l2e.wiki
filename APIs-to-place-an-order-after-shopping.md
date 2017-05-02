### [cart/summary](https://github.com/sagarKumar77/l2e/wiki/Cart-summary-API)
    To get the cart summary and information.

### [cart/teaser](https://github.com/sagarKumar77/l2e/wiki/Cart-teaser-API)
    To get the product details that the user may want to buy before checkout (based on previous orders).

### [cart](https://github.com/sagarKumar77/l2e/wiki/Cart-API)
    To get the complete information about the cart.

### [set-current-address](https://github.com/sagarKumar77/l2e/wiki/Set-current-address-API)
    Changes the delivery address and internally performs qc_validation and returns qc_validation_errors_data.

### [order/potential/create](https://github.com/sagarKumar77/l2e/wiki/Create-potential-order-API) 
    To create the order from the cart (Internally performs qc_validation and checks for gift items).

### [order/gifts](https://github.com/sagarKumar77/l2e/wiki/Order-gifts-API) 
    To Post gift message; API returns details of shipments and order split details(if orders is split).

### [order/shipment](https://github.com/sagarKumar77/l2e/wiki/Order-shipment-API)
    To get details of payment options,order,wallet options and vouchers.

### [voucher/add](https://github.com/sagarKumar77/l2e/wiki/Add-voucher-API)
    API is triggered when voucher is applied to an order.

### [voucher/delete](https://github.com/sagarKumar77/l2e/wiki/Remove-voucher-API)
    API is triggered when voucher is removed.

### [order/create](https://github.com/sagarKumar77/l2e/wiki/Create-order-API)
    To place an order and returns complete information about placed order and also the additional message to be displayed to the user.

### [member/login](https://github.com/sagarKumar77/l2e/wiki/Member-login-API)
    API is called when user logs in to the account.

### [member/login/social](https://github.com/sagarKumar77/l2e/wiki/Member-login-social-API)
    API is called when user signs in using social media.

### [member/password/reset](https://github.com/sagarKumar77/l2e/wiki/Member-password-reset-API)
    API is called when user initiates reset password from login screen. 

### member/create/social
    API is called when user signs up using social media and is similar to member/login/social but takes an additional request parameter, "city_id".


### [change-city](https://github.com/sagarKumar77/l2e/wiki/Change-city-API) 
###### _API currently unused_ 
    To change the selected city.

### [get-area-info](https://github.com/sagarKumar77/l2e/wiki/Get-area-information-API)
###### _API currently unused_
    To get all the details about the areas in the city.


### [update-version-number](https://github.com/sagarKumar77/l2e/wiki/Update-version-number-API)
###### _API currently unused_
    To update the version number of the app.