# How to create an integration between Fakturownia and Pipedrive? #

This example shows you how to create a simple integration between **Fakturowania** and **Pipedrive** using **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** platform.

This example integration allows you to automatically add one Contact in **Fakturownia** after Person will be created in  **Pipedrive**.

To perform this integration you must create one **Microservice** on **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** platform. If you want to know what a **Microservice** is, please go ahead and read about it on our <a href="https://github.com/c-534/documentation/wiki/Quick-Start#Microservice" target="_blank">wiki page</a>!

##  **What you'll need to proceed**:
* **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account (you can create it for free <a href="https://app.c-534.io/profile/signup" target="_blank">here</a>.)
* **<a href="http://https://www.smsapi.pl/" target="_blank">Fakturownia</a>** account (click <a href="https://app.fakturownia.pl/signup" target="_blank">here</a> for a free trial.)
* **<a href="http://Pipedrive.com" target="_blank">Pipedrive</a>** account (click <a href="https://app.Pipedrive.com/register" target="_blank">sign up</a> for a free trial.)

**Let's begin!**

## **Fakturownia setup**
From **Fakturownia** you will need:
* Fakturownia API url
* Fakturownia API token

If you looking for information about how to obtain **API token**, see <a href= "https://github.com/fakturownia/api#api-token">API token guide</a>. You also need **API url**, in this case it will be:
```
https://YOUR_DOMAIN.fakturownia.pl/clients.json
``` 
Remember to replace "YOUR_DOMAIN", by name choosen when signed up **Fakturowania**. After you prepare all of these information, you can move to next step. 

## **c-534.io setup**
To get started with this integration you will need an Microservice. To  create Microservice in c-534.io, follow these steps:

1. Import a ready **Microservice** code from our **GitHub** repository to your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account just by clicking this <a href="https://app.c-534.io/microservice/template-add/https://raw.githubusercontent.com/c-534/templates/master/fakturownia/pipedrive/create_fakturownia_contact_from_pipedrive_notification.json" target="_blank">link</a>. This **Microservice** task will be to create new Contact in **Fakturownia** when nwe Person would be crated in **Pipedrive**. Fill below all the data you obtaind during **Fakturownia** setup ( as outlined by the green box):

![](https://raw.githubusercontent.com/c-534/templates/master/_img/c534_pipedrive_fakturowania_create_microservice.png) 
1. Click "Save".
1. After clicking the "Save" button the url in your browsers' bar will be updated with url of newly created **Microservice**. You will need the last part of this url (it's called "urlsafe"), e.g.:
```
https://app.c534.io/microservice/config/YOU_WILL_NEED_THIS_PART
```
Copy your urlsafe for later use. It will be needed during **Pipedrive** setup.

Now you are all set in c-534.io!

## **Pipedrive setup**
In **Pipedrive** you will need to setup a notification to **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** for an event when a new Person is added in Pipedrive. So let's get started!

1. Go to your **Pipedrive** settings page.
1. Choose "Push notifications" from the left panel.  
![](https://github.com/c-534/templates/blob/master/_img/pipedrive_push_notifications_edited.png)
1. Click "Create new notification".
![](https://github.com/c-534/templates/blob/master/_img/pipedrive_create_new_push_notifications_button_edited.png)
1. In the field "URL" paste this prepared URL:
```
http://app.c-534.io/rest-json/HERE_URLSAFE_WHICH_YOU_OBTAINED_DURING_C-534_SETUP
```  
<ol start=5>
<li>In the field "Events" paste this event type:</li>
</ol>
```
added.person
```
![](https://github.com/c-534/templates/blob/master/_img/pipedrive_create_new_push_notifications.png)  
<ol start=6>
<li>Click "Save"</li>
</ol>

Now you have everything configured in **Pipedrive**!

## **Now you have completed all the required steps!**
Now, you can get the benefits of your newly created integration. Add a new Contact in **Pipedrive**, and in a few seconds, it will appear on **Fakturownia**. If something went wrong don't hesitate and <a href="http://www.c-534.io/contact-us/" target="_blank">contact us</a>. We will be glad to give you a hand!
