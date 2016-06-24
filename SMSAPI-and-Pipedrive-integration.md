# How to create an integration between SMSAPI and Pipedrive? #

In this example I'll show you how to create a simple integration between **SMSAPI** and **Pipedrive** using **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** platform.

This integration will send one SMS through **SMSAPI** when Deal will change it's status in **Pipedrive**. This is just an example of one integration that you can create with our platform. Use c-534.io to integrate SMSAPI with other applications!

To create this integration on your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account you'll need to create three **Microservices** in **<a href="http://app.c-534.io" target="_blank">c-534.io</a>**. If you want to know what a **Microservice** is, please go ahead and read about it on our <a href="https://github.com/c-534/documentation/wiki/Quick-Start#Microservice" target="_blank">wiki page</a>!

##  **What you'll need to proceed**:
* **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account (you can create it for free <a href="https://app.c-534.io/profile/signup" target="_blank">here</a>.)
* **<a href="http://https://www.smsapi.pl/" target="_blank">SMSAPI</a>** account (click <a href="https://www.smsapi.pl/rejestracja#/" target="_blank">here</a> for a free trial.)
* **<a href="http://Pipedrive.com" target="_blank">Pipedrive</a>** account (click <a href="https://app.Pipedrive.com/register" target="_blank">sign up</a> for a free trial.)

# Let's create and integrate your Microservices!


1. Start by creating a Microservice that will be receiving data about any changes from Pipedrive. Import a ready **Microservice** code from our **GitHub** repository to your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account. You can do it by clicking this <a href="https://app.c-534.io/microservice/template-add/https://raw.githubusercontent.com/c-534/templates/master/pipedrive/SMSAPI/01_obtain_the_push_data_and_get_persons_from_pipedrive.json" target="_blank">link</a>. **Microservice** task will be able to receive PUSH notification from **Pipeline** after every action that you later describe. 
Write the name of your first Microservice and create a group for your integrated services :

![](https://raw.githubusercontent.com/c-534/templates/master/_img/pipedrive_create_first_microservice.png)  
1. Click "Save".
1. After clicking the "Save" button the url in your browsers' bar will be updated with url of newly created **Microservice**. You will need the last part of this url (it's called "urlsafe"), e.g.:
```
https://app.c534.io/Microservice/config/YOU_WILL_NEED_THIS_PART
```
Copy your urlsafe for later use. It will be needed during **Pipedrive** setup.

Now you are all set for configuring **Pipedrive**!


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
deal.updated
```

<ol start=6>
<li>Click "Save"</li>
</ol>
Go to **Personal** > **API** and grab your private token. It will be needed in **Transformation**.
Now you have everything configured in **Pipedrive**!

## c-534.io setup

You can start by configuring **Transformation** of the first **Microservice** that you've created. Put your name of the second process (**process_name**) that you will create in a minute and your Pipedrive **token**. Optionally you can change the number and/or names of your **pipelines** if they differ from the lines on your account.
![](https://raw.githubusercontent.com/c-534/templates/master/_img/pipedrive_SMSAPI_first_transformation.png)
Now you are ready to create your **second** Microservice that will obtain the rest of the data needed in order to write transformation. To set up your Microservice, copy your private **Pipedrive token** one more time and click this <a href="https://app.c-534.io/microservice/template-add/https://raw.githubusercontent.com/c-534/templates/master/pipedrive/SMSAPI/02_get_data_of_a_person_and_make_smsapi_url.json" target="_blank">link</a> to create your second Microservice. Now use your token and put it into parameters as in the picture.
![](https://raw.githubusercontent.com/c-534/templates/master/_img/pipedrive_create_second_microservice.png) 
Go to **Transformation** and write the process name of the **third Microservice** that you will create in a minute. Then fill the data about your SMSAPI account: SMSAPI_USERNAME, SMSAPI_PASSWORD - is has to be MD5 password that you can find in your **SMSAPI settings**, SMSAPI_MESSAGE_TYPE - PRO type is default, to find detailed information about other types of messages check out the official SMSAPI documentation [here](https://www.smsapi.pl/assets/files/api/SMSAPI_http_en.pdf), SMSAPI_TEL_NUM - change just a string with country phone prefix.
![](https://raw.githubusercontent.com/c-534/templates/master/_img/pipedrive_SMSAPI_second_transformation.png)

Finally! Create your **third** Microservice by clicking  <a href="https://app.c-534.io/microservice/template-add/https://raw.githubusercontent.com/c-534/templates/master/pipedrive/SMSAPI/03_send_sms_through_a_url.json" target="_blank">here</a> and save it.  Your settings in third Microservice should looke like this:
![](https://raw.githubusercontent.com/c-534/templates/master/_img/pipedrive_create_third_microservice.png)

## You have completed all the required steps!
Now you can move a Deal and in a matter of seconds, the contact person connected with a deal should receive an SMS. If something went wrong don't hesitate and <a href="http://www.c-534.io/contact-us/" target="_blank">contact us</a>. We will be glad to give you a hand!