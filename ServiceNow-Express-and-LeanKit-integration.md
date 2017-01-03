# How to create an integration between ServiceNow Express and LeanKit? #

In this example, I'll show you how to create a simple integration between ServiceNow Express and LeanKit using **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** platform.

This integration will create one **LeanKit** card when a new Incident will be created in **ServiceNow Express**.

In order to create this integration on your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account, you'll need to create one **Microservice** in **<a href="http://app.c-534.io" target="_blank">c-534.io</a>**. If you want to know what a **Microservice** is please go ahead and read about it on our <a href="https://github.com/c-534/documentation/wiki/Quick-Start#microservice" target="_blank">wiki page</a>!

What you'll need to proceed:
* **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account (you can <a href="https://app.c-534.io/profile/signup" target="_blank">sign up</a> for a free trial)
* **<a href="http://www.servicenow.com/products/express/smb-service-management-software.html" target="_blank">ServiceNow Express</a>** account (you can <a href="http://www.servicenow.com/products/express/smb-service-management-software.html" target="_blank">sign up</a> for a free trial)
* **<a href="http://leankit.com" target="_blank">LeanKit</a>** account (you can <a href="http://info.leankit.com/get-leankit" target="_blank">sign up</a> for a free trial)

**Let's start!**  

## LeanKit setup
From **LeanKit** you will need to get your chosen Board Id and Lane Id where you want new cards to be created by the integration.   

Here's how to do it:

1. To get your Board Id just open your **LeanKit** board (where you want new cards to be created) in a browser. You should see a similar url in your browsers' address bar:  
```
https://{account_name}.leankit.com/Boards/View/{boardId}#workflow-view
```  
Copy the {boardId} part e.g. into the text editor, you will need this later.
<ol start=2>
<li>You will also need Lane Id from your <strong>LeanKit</strong> board and a Card Type Id. To get those please use this url:</li>
</ol> 
```
https://{account_name}.leankit.com/kanban/api/board/{boardId}/GetBoardIdentifiers
```
Fill in this url with your accountname and Board Id obtained the step above and paste it into your browsers' address bar. After hitting enter you should see a JSON API response with all Card Types Ids and Lanes available on chosen board. Please copy one desired Card Type Id and one Lane Id for later use.

Now you have everything what's needed from **LeanKit**.

## c-534.io setup
To get started with this integration you will need to create one **Microservice** in **<a href="http://app.c-534.io" target="_blank">c-534.io</a>**.

Here are the necessary steps to do that:

1. Import a ready **Microservice** code from our **GitHub** repository to your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account just by clicking this <a href="https://app.c-534.io/microservice/template-add/https://raw.githubusercontent.com/c-534/templates/b9ca6ac2b45e5a0ef579f3180c6efd58346db551/servicenow/service_now_express_leankit/create_leankit_card_from_servicenow_express_incident.json" target="_blank">link</a>. This **Microservice** task will be to create new cards in **LeanKit** when new Incidents would be created in **ServiceNow Express**. The keys "board_id" and "lane_id" you obtained during the **LeanKit** setup. Fill in those plus your **LeanKit** user name and password like in the green box below:
![](https://github.com/c-534/templates/blob/master/_img/c534_sne_leankit_new_microservice.png).
1. Click "Save".
1. Now go to "Transformation" tab and fill in your desired Card Type Id from **LeanKit** you obtained during "LeanKit setup". This is the card type which will be created in **LeanKit** by the integration.
![](https://github.com/c-534/templates/blob/master/_img/c534_transfromation.png).
1. After clicking the "Save" button the url in your browsers' bar will be updated with url of newly created **Microservice**. You will need the last part of this url (it's called "urlsafe"), e.g.:
```
https://app.c534.io/microservice/config/YOU_WILL_NEED_THIS_PART
```
Copy your urlsafe for later use. It will be needed during **ServiceNow Express** setup.

Now you are all set in c-534.io!

## ServiceNow Express setup
In **ServiceNow Express** you will need to create one Business Rule and one "REST message" definition.
Let's start from the creation "REST message".

1. You will need endpoint url to create new "REST message".
The endpoint you need to use should be:
```
https://prod-k534-lit534.appspot.com/rest-json/URLSAFE_OF_YOUR_MICROSERVICE
```
Because of ServiceNow Express limitation of endpoint maximum size, you will need to create short version of The endpoint url. Let's open <a href="https://goo.gl/" target="_blank">Google Url Shortener</a> and paste long version of endpoint url as below:
![](https://github.com/c-534/templates/blob/master/_img/google_url_shortener.png).

Then click "SHORTEN URL".You will receive shorter version of The endpoint url:
```
https://goo.gl/SHORT_VERSION_OF_LINK
```
Copy the entire link.
<ol start=2>
<li>Now add a new "REST message" definition</li>
</ol>
![](https://github.com/c-534/templates/blob/master/_img/snexpress_new_rest_message.png).

Fill in the endpoint with c-534.io shorter link copied earlier in this tutorial.
![](https://github.com/c-534/templates/blob/master/_img/sn_new_rest_message.png).
<ol start=3>
<li>Now you can click "Submit" to save newly created "REST message".</li>
</ol>
<ol start=4>
<li>Click on you newly created "REST message" to configure it. Then on "HTTP Methods" section click on "post"</li>
</ol>
![](https://github.com/c-534/templates/blob/master/_img/sn_rest_message_edit.png).

and fill inputs as below:

![](https://github.com/c-534/templates/blob/master/_img/sn_post_edit.png).
<ol start=5>
<li>Now you can click "Update" to save newly created "REST message".</li>
</ol>
<ol start=6>
<li>Add a new Business Rule in ServiceNow Express. It's like defining an action in response to new Incident created in ServiceNow Express.</li>
</ol>
![](https://github.com/c-534/templates/blob/master/_img/new_business_rule.png).
<ol start=7>
<li>Setup new Business Rule (fill in according to green boxes below):</li>
</ol>
![](https://github.com/c-534/templates/blob/master/_img/edit_business_rule1.png).
![](https://github.com/c-534/templates/blob/master/_img/edit_business_rule2.png). 
<ol start=8>
<li>Click "Submit" to save newly created Business Rule.</li>
</ol>
Now you have everything configured in **ServiceNow Express**!

## Now you have completed all the required steps!
Now you can create a new Incident in **ServiceNow Express**, in a matter a couple of seconds you should see a new card created in **LeanKit**. If something went wrong don't hesitate and <a href="http://www.c-534.io/contact-us/" target="_blank">contact us</a>. We will be glad to give you a hand!