# How to create an API integration between your CRM & ERP applications?#
Need to set an API integration between CRM & ERP - than take a look at this example we've prepared based on MYOB Exo and Pipedrive  .

In this example we'll show you how to create a simple integration between **MYOB Exo** and **Pipedrive** using **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** platform.

This integration will add one Contact in **MYOB Exo** when a new Person will be created in **Pipedrive**.

In order to create this integration on your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account you'll need to create one **Microservice** in **<a href="http://app.c-534.io" target="_blank">c-534.io</a>**. If you want to know what a **Microservice** is please go ahead and read about it on our <a href="https://github.com/c-534/documentation/wiki/Quick-Start#microservice" target="_blank">wiki page</a>!

What you'll need to proceed:
* **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account (you can <a href="https://app.c-534.io/profile/signup" target="_blank">sign up</a> for a free trial)
* **<a href="http://myob.com.au/products/medium-business/enterprise-solutions/exo-business-1258093884366" target="_blank">MYOB Exo</a>** API access (currently this tutorial will work only with on-premise MYOB Exo installations)
* **<a href="http://pipedrive.com" target="_blank">Pipedrive</a>** account (you can <a href="https://app.pipedrive.com/register" target="_blank">sign up</a> for a free trial)

**Let's start!**  

## MYOB Exo setup
From **MYOB Exo** you will need:
* MYOB Exo API url
* MYOB Exo API token
* user name and password for the user with allowed API access

Prepare all of these information, you will need this later.

If you need help on how to setup **MYOB Exo** for API access please refer to the MYOB documentation:
<a href="http://help.myob.com.au/exo/onthego/releasenotes/131/MYOB%20EXO%20Business%20Services%20Release%20Notes.pdf" target="_blank">MYOB EXO Business Services</a>.

Now you have everything what's needed from **MYOB Exo**.

## c-534.io setup
To get started with this integration you will need to create one **Microservice** in **<a href="http://app.c-534.io" target="_blank">c-534.io</a>**.

Here's how to do that:

1. Import a ready **Microservice** code from our **GitHub** repository to your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account just by clicking this <a href="https://app.c-534.io/microservice/template-add/https://raw.githubusercontent.com/c-534/templates/master/myob_exo/pipedrive/create_myob_exo_contact_from_pipedrive_notification.json" target="_blank">link</a>. This **Microservice** task will be to create new Contact in **MYOB Exo** when new Person would be created in **Pipedrive**. Fill below all the data you obtained during **MYOB Exo** setup (as outlined by the green box):
![](https://github.com/c-534/templates/blob/master/_img/c534_microservice_transformation_myob_exo_and_pipedrive_edited.png)
1. Click "Save".
1. After clicking the "Save" button the url in your browsers' bar will be updated with url of newly created **Microservice**. You will need the last part of this url (it's called "urlsafe"), e.g.:
```
https://app.c534.io/microservice/config/YOU_WILL_NEED_THIS_PART
```
Copy your urlsafe for later use. It will be needed during **Pipedrive** setup.

Now you are all set in c-534.io!

## Pipedrive setup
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

## Now you have completed all the required steps!
Now you can create a new Person in **Pipedrive**, in a matter of couple of seconds you should see a new Contact created in **MYOB Exo**. If something went wrong don't hesitate and <a href="http://www.c-534.io/contact-us/" target="_blank">contact us</a>. We will be glad to give you a hand!