# Breaking changes (August 2022)

> Shopify recently has updated their GraphQL and REST API policy. As a result, we are not able to access order object
> related to the user payment, rendering us not able to provide our merchants the reference number and customer's mobile
> number.
> 
> However your Shopify orders will still be processed as  normal just not able to fulfill some advanced requirement.
> 
> Kindly refer to their response to our queries:
![image](https://user-images.githubusercontent.com/2503209/191220011-85a93bbb-15b9-46d3-9083-78badabfe247.png)


### Installation URL:
> **https://accounts.shopify.com/store-login?redirect=settings%2Fpayments%2Falternative-providers%2F1058395**


## Getting Started

### New merchant

* Click on the Add app button

![image](https://user-images.githubusercontent.com/34327646/165216827-e6278130-59a9-4fcc-83a2-6b28ae1da0b6.png)


* Click on Install app on top right corner if you agree to our privacy policy.

![image](https://user-images.githubusercontent.com/34327646/165216868-0014a708-245b-4dfe-ad49-c22b19daaf2d.png)


* Soon, merchants will be redirected back to the Shopify Store page, with the Pop-up form displaying the app successfully installed. Merchants need to enter their account credentials before being able to use the payment app.

* Merchant can go to the [Merchant Portal](https://portal.merchant.razer.com/index.php?mod=authentication&opt=login) , under Merchant Profile > General Info to locate the Verify & Secret Key.

![Group 47](https://user-images.githubusercontent.com/34327646/180917152-113c81ac-7143-45df-9dae-db40144c27c4.png)


*  After clicking the submit button, merchants will be redirected to the Payments Settings page.

![image](https://user-images.githubusercontent.com/34327646/165217025-ac287ab1-a927-4445-bf82-18668bc939f9.png)


* Merchants need to click on the Activate Razer Merchant Services to enable the payment gateway app. ( Make sure the Enable test mode checkbox is unticked)

![image](https://user-images.githubusercontent.com/34327646/165217064-9cffcc24-3883-4cd6-b24f-9dbb3ad741d8.png)


* After activated, merchants can now locate the new app in their store payment page !

![image](https://user-images.githubusercontent.com/34327646/165217137-a9adb25e-8cd6-41eb-8893-8d90ea11eecd.png)


### Existing Merchant

* For existing merchants, they should perform the same steps from above for installation. However, existing merchants are also encouraged to deactivate the old Shopify app.

### Deactivation

* Go to the Homepage in Shopify Store, click on the Settings on the bottom left corner.

![image](https://user-images.githubusercontent.com/34327646/165217271-075668ef-00aa-48d3-a88c-e93451ac432b.png)


* Click on the Payment Tab and select the existing Shopify app ( should be the upper one according to installed time). Then click on the manage button.

![image](https://user-images.githubusercontent.com/34327646/165217339-915c1e7c-0621-411e-9546-39378a006e1a.png)


* Scroll to bottom and click on the Deactivate Razer Merchant Services button and click confirm button in the confirmation pop-up.

![image](https://user-images.githubusercontent.com/34327646/165217387-ff522546-726d-4511-994c-92c24e557fd1.png)


### For existing merchants acknowledgement, the existing app will expire on 30th June 2022 which indicates the merchant will no longer be able to transact through the old application services.


# Troubleshooting

* Error when checkout: 

> There was a problem with the payment service. Please select a different payment method or try again later.

![](http://www.molpay.com/v3/images/shopify/error.jpg)

## Solution

Remove existing Razer Merchant Services payment option and follow this guide again until Razer Merchant Services Hosted Payment appear.