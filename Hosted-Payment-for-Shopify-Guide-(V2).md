
# Hosted Payment for Shopify Guide

### Installation URL:
> **https://apps.shopify.com/razer-merchant-services**

```
NOTE: if nothing happened after logging in to Shopify account, try manually entering the following URL 
in the address bar

https://<your-shopify-shop>.myshopify.com/admin/authorize_gateway/1030316

```

## Getting Started

* Open the installation URL above, your page will be redirected to a login page to authorize the installation of the  Hosted Payment for Shopify.

* After login, you will be redirected to the installation page. Click on the **Install payment provider**

*  Goes to “Apps” and select “Razer Merchant Services”

![image](https://user-images.githubusercontent.com/34327646/164585257-8e85b817-6602-4011-9575-50fbce9b7179.png)

* Scroll down to bottom and click on “Select store” button

![image](https://user-images.githubusercontent.com/34327646/164585321-612b9638-675a-49c5-a928-878ea84e08c4.png)

* Hover over “RMS HostedPayment Test” and click on “Install app”

![image](https://user-images.githubusercontent.com/34327646/164585378-a74c2c79-507f-46f0-b404-c34ef65b0a9a.png)

* Test Payment Account Credential
Please fill in the given Merchant ID and verify Key and secret Key from RMS Portal.

![image](https://user-images.githubusercontent.com/34327646/164585559-28654b7b-2d81-4559-a60c-cfe3c5e641ab.png)

* Please uncheck the Sandbox Mode before testing payment
- Click on the “Submit” button to make sure app installed
- Next, click on the “eye 👁” icon beside Online Store to redirect to test store

* Click Activate Razer Merchant Services Hosted Payment.

## Before moving to test payment, please ensure these requirements below are met.

* In the shopify app page, Goes into “Setting”

![image](https://user-images.githubusercontent.com/34327646/164585678-62e40014-3b39-40b2-b6bc-ac6cbb95a794.png)

* In setting page, select “Payment” in the side tab

![image](https://user-images.githubusercontent.com/34327646/164585705-39c74ac4-ee43-43ec-9382-82f280afccb6.png)

* Scroll down to Alternative Payment methods, make sure “ Razer Merchant
Services” is selected. 
* For different payment captures modes will reflect in different status and course of
action in payment flow.

* Automatic - Authorized payment will automatically be captured.
* Manual - Merchant have to capture authorized payment manually in Orders

![image](https://user-images.githubusercontent.com/34327646/164585803-7af42143-49a2-4061-b6e9-d29b7868083d.png)


## How to perform test payment

* To test the payment process, select the product in test store and add it to the cart.
* Click on the cart icon, and proceed to click on the “Check out” button.

![image](https://user-images.githubusercontent.com/34327646/164586028-f670f921-02c1-4af1-862c-a6d6d47ec6c9.png)


* Fill in dummy Delivery Information, and proceed to click on “ Complete order”

![image](https://user-images.githubusercontent.com/34327646/164586062-a501c96c-5a4d-4871-a1f9-36dc51c76d4d.png)


* After that, the customer will redirect to the Payment Page, fill in dummy data for
Phone number and Email is required to proceed the test payment.
* Select one of the Payment Methods available, and select on the payment
channels available.

![image](https://user-images.githubusercontent.com/34327646/164586127-8453aa81-8c17-4eb1-a3b5-aa2c9d61fdab.png)


* For example, if the selected channel is visa card payment. Customers will be able to see the pop-up (picture above) to fill in the card details for payment

![image](https://user-images.githubusercontent.com/34327646/164586174-057efa54-b5a2-4ed0-a1ca-a44b7d465e86.png)

## How to perform refund

* Goes to Shopify app page, select “ Orders”

![image](https://user-images.githubusercontent.com/34327646/164586240-0bf5f0d0-1076-499c-9528-685ae6b9077a.png)


* Tested payment should be able to display in the order list after successful
payment.
* Select one of the non-expiring order records.
* Refund: 15 mins interval (sandbox)
* Refund: 7-14 days (Actual)

![image](https://user-images.githubusercontent.com/34327646/164586316-9a430181-7a11-497b-9f42-9961060a9ff3.png)


* Select refund to proceed with the order refund action or you can select “CancelOrder” in More action dropdown list, which will void the order and refund full payment.

![image](https://user-images.githubusercontent.com/34327646/164586366-3fa307d8-9b19-40ff-94ef-fdc7c0ae332a.png)


* If you proceed with the refund button, you will be redirected to this refund page where you are required to fill in the refund item quantity / refund amount.
* After fill-in the information, the user can click on “Refund button” (18) to confirm the refund action.

![image](https://user-images.githubusercontent.com/34327646/164586430-4de97170-cf18-484e-a5bf-f1196ea34cec.png)



## How to perform test on Installment payment

* Fill in the phone number and email
* Select Buy Now, Pay Later Methods
* Select channels available

![image](https://user-images.githubusercontent.com/34327646/164586511-5e895b57-b066-4d91-a4c1-fc9d1a1b22a4.png)


*  Scan on the QR code by using the mobile devices to proceed installment payment.

![image](https://user-images.githubusercontent.com/34327646/164586550-532e0617-d908-4717-a259-83c3e5dbabf3.png)


* Please ensure to switch Payment Capture to Automatic , as Buy Now Pay Later channels does not support authorization. (Manual)


# Troubleshooting

* Error when checkout: 

> There was a problem with the payment service. Please select a different payment method or try again later.

![](http://www.molpay.com/v3/images/shopify/error.jpg)

## Solution

Remove existing Razer Merchant Services payment option and follow this guide again until Razer Merchant Services Hosted Payment appear.