## Introduction
This manual is for the installation, configuration and the use of the payment module for WooCommerce and Moneta Payments. 

System requirements:
* PHP 7.0 or greater,refer to https://www.php.net/downloads.php 
* WooCommerce 2.5 requires WordPress 4.1+, WooCommerce 2.6 requires WordPress 4.4+, refer to https://wordpress.org/download/
* WP Memory limit of 128 MB or higher
* MySQL 5.6 or greater (or MariaDB 10 or greater)
* Moneta Payments Merchant ID / password
* Moneta Payments payment plugin distribution package: woocommerce-_plugin.zip from the code section of the repository.

Before we dive into installation part, we have the below assumptions:
* You have installed WordPress and WooCommerce properly
* You have WordPress administrator login details
* Your WooCommerce website MUST be accessible on internet with below URL format:
http://www.your_ecommerce_domain.com/anything    or http://your_public_ip:port/anything  
The following are not supported by the plugin:
http://localhost:anyport/anything  or http://127.0.0.1/anything 

_There’s a server-to-server transmission between Moneta gateway and the WooCommerce website. When transaction completes on Moneta gateway, the gateway will notify merchant’s WooCommerce website asynchronously via HTTP post. If the website is not visible to Moneta gateway, the HTTP post will fail. This results in the payment data in WooCommerce being inconsistent._

Notes:
* We recommend before getting started you take a full backup of your website.
* Installation & screenshots are based on WordPress 5.1.1 and WooCommerce 3.6.1 version.

 
## Installation & Configuration

1.	Install the plugin like any WordPress extension by going to Plugins > Add New > Upload Plugin
![install1](https://user-images.githubusercontent.com/20408449/64354501-7ba82680-cff7-11e9-9ad3-bf808ed7b735.png)
 
2.	Once installed you should see the message:
![install2](https://user-images.githubusercontent.com/20408449/64354628-b4e09680-cff7-11e9-9f88-1929d4c290bc.png)
	
3.	Then click Activate Plugin button to activate this payment plugin. 
4.	Next go to Plugins > Installed Plugins, click on the Settings to go to the Payments Settings page:
![install4](https://user-images.githubusercontent.com/20408449/64354780-fb35f580-cff7-11e9-98ec-6e8f8a39960a.png)

5.	On the Payment Settings page you will see the following form fields which must be populated. Please enter them with below values and click ‘Save Changes’ button. All fields are required.
* Check on the Enable Moneta Gateway checkbox to enable the payment gateway 
* Title: name of the payment method
* Description: (Pay via Moneta)description which the customer sees during checkout
* Test Mode : make the Enable Test Mode checkbox checked for testing or unchecked for live
* Merchant ID: (replace with your merchant ID, should be several digits e.g. 666888)
* Password: (replace with your API password, should be several digits e.g. 1234) 
* Brand ID: (replace with your brand ID, should be several digit e.g. 222) 
* Payment mode: there are three options to choose: Iframe/Redirect/HostedPaypage
* Payment action: select PURCHASE to process normal sales or AUTH to process authorizations which must be captured or voided afterwards.
* Logging: tick this box to log the transaction callback and Check Status responses. It is recommended to have this enabled.

## Captures
To capture a transaction, find the transaction you need to capture in the Orders section. To be eligible for capture it must have a status of "On hold".

![image](https://user-images.githubusercontent.com/20408449/69810800-98ae5900-11e4-11ea-854b-eaec02fd6be5.png)

Click on the transaction to bring up the Edit order screen and on the right hand side of the screen you will see the Order actions dropdown. Select Capture Online and hit Update.
![image](https://user-images.githubusercontent.com/20408449/69811053-238f5380-11e5-11ea-89ba-b002830a8468.png)

The status of the transaction will now change to Completed. You should also verify in the backoffice that the transaction status has changed from AUTHORIZED to SET FOR CAPTURE.

## Voids
As with Captures, you can only void a transaction with a status of On hold. Simply locate the transaction in the Orders section, click on the transaction to bring up the Edit order screen and under Order actions select VOID Online.
![image](https://user-images.githubusercontent.com/20408449/69812532-35bec100-11e8-11ea-9c6c-ec43c432310b.png)

The status of the transaction will now change to Cancelled. You should also verify in the backoffice that the transaction status has changed from AUTHORIZED to VOID.

## Refunds
To carry out a refund is simple.
1.	Just go to the WooCommerce > Orders, it will show all the finished order lists:
![refunds1](https://user-images.githubusercontent.com/20408449/64356406-bbbcd880-cffa-11e9-9fb9-ccf7ae2e9ebd.png)
 
2.	Click on the order which you want to make the refund, then it goes to the order detail page:
![refunds2](https://user-images.githubusercontent.com/20408449/64356485-ddb65b00-cffa-11e9-9511-5e76ae61bff4.png)

3.	Click on the button ‘Refund’, then the refund detail section will appear, you can either enter the quantity of the product to refund or enter the amount in the box below the item.
![refunds3](https://user-images.githubusercontent.com/20408449/64356614-0ccccc80-cffb-11e9-9727-36f2ab8a077d.png)
 
4.	This can be verified in the merchant's back office tool also.
 
## Security
1.	Do I need to use SSL/TLS on my payment pages?

Yes, for a couple of reasons:
* It's more secure. In particular, it significantly reduces your risk of being exposed to a man-in-the-middle attack.
* Users correctly feel more comfortable sharing their payment information on pages visibly served over HTTPS. Your conversion rate is likely to be higher if your pages are served over SSL/TLS, too.
2.	What if I don't want to set up SSL/TLS yet?
* You can test your page--but not live transactions--before installing your SSL/TLS certificate. You don't need to enable HTTPS until you're ready to go live.
* To test live transactions without your own SSL/TLS certificate, you could host your site with a provider that provides a secure subdomain.
