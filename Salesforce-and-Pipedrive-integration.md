# How to create an integration between Salesforce and Pipedrive? #

In this example I'll show you how to create a simple integration between **Salesforce** and **Pipedrive** using **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** platform.

This integration will add one Account in **Salesforce** when a new Organization will be created in **Pipedrive**.

In order to create this integration on your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account you'll need to create one **Microservice** in **<a href="http://app.c-534.io" target="_blank">c-534.io</a>**. If you want to know what a **Microservice** is, please go ahead and read about it on our <a href="https://github.com/c-534/documentation/wiki/2.-Quick-Start#microservice" target="_blank">wiki page</a>!

What you'll need to proceed:
* **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account (you can <a href="https://app.c-534.io/profile/register" target="_blank">register</a> for a free trial)
* **<a href="http://www.salesforce.com" target="_blank">Salesforce</a>** account (you can <a href="https://www.salesforce.com/form/signup/freetrial-sales.jsp" target="_blank">register</a> for a free trial)
* **<a href="http://pipedrive.com" target="_blank">Pipedrive</a>** account (you can <a href="https://app.pipedrive.com/register" target="_blank">register</a> for a free trial)

**Let's start!**  

## Salesforce setup
To get started with this integration you will need to create a new OAuth application in **Salesforce**. Here's how to do that:

1. Login to your **Salesforce** account.
1. Go to your accounts' "Setup Home".
1. In "Quick find" box enter: "Apps".
1. Select "Apps".
1. Under the table "Connected Apps" click "New".
1. Fill in the required fields.
1. Check the box "Enable OAuth Settings".
1. In the "Callback URL" box paste:
```
https://app.c-534.io/connect-salesforce-access-token
```
<ol start=9>
<li>From the "Available OAuth Scopes" list choose "Full access (full)" and click "Add".</li>
<li>Click "Save".</li>
<li>Now copy (into e.g. a text editor) your "Consumer Key" and "Consumer Secret". You will need this later.</li>
</ol>

If you need more information what's going on here, you can check the **<a href="https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/quickstart_oauth.htm" target="_blank">Salesforce documentation</a>** for more details.

Now you have everything what's needed from **Salesforce**!

## c-534.io setup
To get started with this integration you will need to create one **Microservice** in **<a href="http://app.c-534.io" target="_blank">c-534.io</a>**.

Here's how to do that:

1. Login to your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account.
1. Go to "Company profile".  
![](https://raw.githubusercontent.com/c-534/templates/master/_img/c534_company_profile_edited.png)
1. Go to "Connections" tab.
1. Click "Connect to" and from selector choose "salesforce".  
![](https://raw.githubusercontent.com/c-534/templates/master/_img/c534_connect_to_salesforce_edited.png)
1. In a popup window paste your "Consumer Key" and "Consumer Secret".  
![](https://raw.githubusercontent.com/c-534/templates/master/_img/c534_connection_to_salesforce.png)
1. Click "Connect to salesforce".
1. Now click "Allow".  
![](https://raw.githubusercontent.com/c-534/templates/master/_img/salesforce_allow_access.png)
1. Now both - you **Salesforce** account and you **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account are connected!
1. Now import a ready **Microservice** code from our **GitHub** repository to your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account just by clicking this <a href="https://app.c-534.io/microservice/template-add/https://raw.githubusercontent.com/c-534/templates/master/pipedrive/salesforce/create_a_new_account_in_salesforce_when_a_new_organization_is_added_to_pipedrive.json" target="_blank">link</a>. This **Microservice** task will be to create new Account in **Salesforce** when new Organization would be created in **Pipedrive**. Fill below your instance name from **Salesforce** (as outlined by the green box):
![](https://raw.githubusercontent.com/c-534/templates/master/_img/c534_microservice_transformation_pipedrive_and_salesforce_edited.png)
1. Click "Save".
1. After clicking the "Save" button the url in your browsers' bar will be updated with url of newly created **Microservice**. You will need the last part of this url (it's called "urlsafe"), e.g.:
```
https://app.c534.io/microservice/config/YOU_WILL_NEED_THIS_PART
```
Copy your urlsafe for later use. It will be needed during **Pipedrive** setup.

Now you are all set in c-534.io!

## Pipedrive setup
In **Pipedrive** you will need to setup a notification to **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** for an event when a new Organization is added in **Pipedrive**. So let's get started!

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
added.organization
```
![](https://raw.githubusercontent.com/c-534/templates/master/_img/pipedrive_create_new_push_notifications_added_organization.png)  
<ol start=6>
<li>Click "Save"</li>
</ol>

Now you have everything configured in **Pipedrive**!

## Now you have completed all the required steps!
Now you can create a new Organization in **Pipedrive**, in a matter of couple of seconds you should see a new Account created in **Salesforce**. If something went wrong don't hesitate and <a href="http://www.c-534.io/contact-us/" target="_blank">contact us</a>. We will be glad to give you a hand!