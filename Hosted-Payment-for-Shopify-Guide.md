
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

* Open the installation URL above, your page will be redirected to a login page to authorize the installation of the  Hosted Payment for Shopify.

* After login, you will be redirected to the installation page. Click on the **Install payment provider**

* Then navigate to Settings --> Payment providers, under box Alternative payment methods --> Choose alternative payment, you will see Razer Merchant Services Hosted Payment, fill in the Merchant ID and verify Key provided by Razer Merchant Services.

![image](https://user-images.githubusercontent.com/19460508/78637498-0bd78280-78dd-11ea-8828-88f4aae214e0.png)

![image](https://user-images.githubusercontent.com/19460508/78637590-3de8e480-78dd-11ea-9d2e-4dc9bfe5cf8d.png)

![image](https://user-images.githubusercontent.com/19460508/78637688-74befa80-78dd-11ea-9423-64260ecf8208.png)

![image](https://user-images.githubusercontent.com/19460508/78637704-7ee0f900-78dd-11ea-9ee7-01e0f4be7504.png)

* Click Activate Razer Merchant Services Hosted Payment.

## Making Payment

* Proceed with the checkout, you will see payment gateway selection, select Razer Merchant Services then click the **Complete Order**.

![](http://www.molpay.com/v3/images/shopify/4.png)

# Troubleshooting

* Error when checkout: 

> There was a problem with the payment service. Please select a different payment method or try again later.

![](http://www.molpay.com/v3/images/shopify/error.jpg)

## Solution

Remove existing Razer Merchant Services payment option and follow this guide again until Razer Merchant Services Hosted Payment appear.