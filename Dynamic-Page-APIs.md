### [get-app-data-dynamic](https://github.com/sagarKumar77/l2e/wiki/API-to-get-dynamic-app-data)
    To get various details which may not be same at every instant or for every client (eg: speciality_stores_info)

### [get-app-data](https://github.com/sagarKumar77/l2e/wiki/get-app-data-API)
    To get information about app, top searches and transaction capabilities.

### [page/dynamic](https://github.com/sagarKumar77/l2e/wiki/page-dynamic-API)
    To get pages which depend on dynamic parameters (eg: user's location to get specialty stores page).

### [store-list](https://github.com/sagarKumar77/l2e/wiki/Store-List-API)
    To get the list of specialty stores.

### [member/referral/appvirality/sync/](https://github.com/sagarKumar77/l2e/wiki/API-to-sync-referral-data)
    To sync the user key of the current login for referral related transactions.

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

### [order/invoice](https://github.com/sagarKumar77/l2e/wiki/Order-invoice-API)
    To get the invoice of an order.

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