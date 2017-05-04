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