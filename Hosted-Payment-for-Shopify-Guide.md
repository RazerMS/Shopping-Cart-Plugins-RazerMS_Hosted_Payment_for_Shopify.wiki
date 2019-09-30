
# Hosted Payment for Shopify Guide

### Installation URL:
> **https://www.shopify.com/login?redirect=%2Fadmin%2Fauthorize_gateway%2F1030316**

#### Sandbox URL:
> **https://www.shopify.com/login?redirect=%2Fadmin%2Fauthorize_gateway%2F1053052**
```
NOTE: if nothing happened after logging in to shopify account, try manually entering the following URL 
in the address bar

https://<your-shopify-shop>.myshopify.com/admin/authorize_gateway/1030316

# sandbox
https://<your-shopify-shop>.myshopify.com/admin/authorize_gateway/1053052
```

## Getting Started

* Open the installation URL above, your page will be redirected to a login page to authorized the installation of the  Hosted Payment for Shopify.

* After login, you will be redirected to the installation page. Click on the **Install payment provider**

* Then navigate to Settings --> Payment providers, under box Alternative payments --> Select additional payment method, you will see MOLPay Hosted Payment, fill in the Merchant ID and verify Key provided by MOLPay.

![](https://molpay.com/v3/images/shopify/shopify_step1.png)
![](https://molpay.com/v3/images/shopify/shopify_step2.png)
![](https://molpay.com/v3/images/shopify/shopify_step3.png)
![](https://molpay.com/v3/images/shopify/shopify_step4.png)

* Click Save.

## Making Payment

* Proceed with the checkout, you will see payment gateway selection, select MOLPay then click the **Complete Order**.

![](http://www.molpay.com/v3/images/shopify/4.png)

# Troubleshooting

* Error when checkout: 

> There was a problem with the payment service. Please select a different payment method or try again later.

![](http://www.molpay.com/v3/images/shopify/error.jpg)

## Solution

Remove existing MOLPay payment option and follow this guide again until MOLPay Hosted Payment appear.