# How to create an integration between ServiceNow and LeanKit? #

In this example I'll show you how to create a simple integration between ServiceNow and LeanKit using **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** platform.

This integration will create one **LeanKit** card when a new Incident will be created in **ServiceNow**.

In order to create this integration on your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account you'll need to create one **Microservice** in **<a href="http://app.c-534.io" target="_blank">c-534.io</a>**. If you want to know what a **Microservice** is please go ahead and read about it on our <a href="https://github.com/c-534/documentation/wiki/2.-Quick-Start#microservice" target="_blank">wiki page</a>!

What you'll need to proceed:
* **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account (you can <a href="https://app.c-534.io/profile/register" target="_blank">register</a> for a free trial)
* **<a href="http://http://www.servicenow.com/" target="_blank">ServiceNow</a>** account (or you can use publicly available <a href="https://demo007.service-now.com/login.do" target="_blank">demo account</a>, User name: admin, Password: admin)
* **<a href="http://leankit.com" target="_blank">LeanKit</a>** account (you can <a href="http://info.leankit.com/get-leankit" target="_blank">register</a> for a free trial)

**Let's start!**  

## LeanKit setup
From **LeanKit** you will need to get your chosen Board Id and Lane Id where you want new cards to be created by the integration.   

Here's how to do it:

1. To get your Board Id just open your **LeanKit** board (where you want new cards to be created) in browser. You should see a similar url in your browsers' address bar:  
```
https://{accountname}.leankit.com/Boards/View/{boardId}#workflow-view
```  
Copy the {boardId} part e.g. into the text editor, you will need this later.
<ol start=2>
<li>You will also need Lane Id from your <strong>LeanKit</strong> board and a Card Type Id. To get those please use this url:</li>
</ol> 
```
https://{accountname}.leankit.com/kanban/api/board/{boardId}/GetBoardIdentifiers
```
Fill in this url with your accountname and Board Id obtained the step above and paste it into your browsers' address bar. After hitting enter you should see a JSON API response with all Card Types Ids and Lanes available on chosen board. Please copy one desired Card Type Id and one Lane Id for later use.

Now you have everything what's needed from **LeanKit**.

## c-534.io setup
To get started with this integration you will need to create one **Microservice** in **<a href="http://app.c-534.io" target="_blank">c-534.io</a>**.

Here are the neccessary steps to do that:

1. Import a ready **Microservice** code from our **GitHub** repository to your **<a href="http://app.c-534.io" target="_blank">c-534.io</a>** account just by clicking this <a href="https://app.c-534.io/microservice/template-add/https://raw.githubusercontent.com/c-534/templates/master/servicenow/leankit/create_leankit_card_from_servicenow_notification.json" target="_blank">link</a>. This **Microservice** task will be to create new cards in **LeanKit** when new Incidents would be created in **ServiceNow**. The keys "board_id" and "lane_id" you obtained during the **LeanKit** setup. Fill in those plus your **LeanKit** user name and password like in the green box below:
![](https://github.com/c-534/templates/blob/master/_img/c534_new_microservice_edited.png).
1. Click "Save".
1. Now go to "Transformation" tab and fill in your desired Card Type Id from **LeanKit** you obtained during "LeanKit setup". This is the card type which will be created in **LeanKit** by the integration.
![](https://github.com/c-534/templates/blob/master/_img/c534_microservice_transformation_edited.png)
1. After clicking the "Save" button the url in your browsers' bar will be updated with url of newly created **Microservice**. You will need the last part of this url (it's called "urlsafe"), e.g.:
```
https://app.c534.io/microservice/config/YOU_WILL_NEED_THIS_PART
```
Copy your urlsafe for later use. It will be needed during **ServiceNow** setup.

Now you are all set in c-534.io!

## ServiceNow setup
In **ServiceNow** you will need to create one Business Rule and one REST message definition. So let's get started!

1. Add a new Business Rule in ServiceNow. It's like defining an action in response to new Incident created in **ServiceNow**.
![](https://github.com/c-534/templates/blob/master/_img/servicenow_business_rule_edited.png)
1. Setup new Business Rule (fill in according to green boxes below):
![](https://github.com/c-534/templates/blob/master/_img/servicenow_business_rule_new_edited.png)
1. Setup "Advanced" properties of Business Rule by pasting this JavaScript code:
```javascript
function onAfter(current, previous) {
    try { 
        var r = new sn_ws.RESTMessageV2('LeanKit', 'post');
        var incident = {
            "number": String(current.number),
            "short_description": String(current.short_description)
        };
        var body = JSON.stringify(incident);
        r.setRequestBody(body);
        var response = r.execute();
        var responseBody = response.getBody();
        var httpStatus = response.getStatusCode();
    }
    catch(ex) {
        var message = ex.getMessage();
    }
}
```
![](https://github.com/c-534/templates/blob/master/_img/servicenow_business_rule_new_code_edited.png) 
<ol start=4>
<li>Click "Submit" to save newly created Business Rule.</li>
<li>Now add a new "REST message" definition. It will be used by Business Rule.</li>
</ol> 
![](https://github.com/c-534/templates/blob/master/_img/servicenow_rest_message_edited.png)  
<ol start=6>
<li>Fill in the endpoint with <strong><a href="http://app.c-534.io" target="_blank">c-534.io</a></strong> along with <strong>Microservice</strong> urlsafe you copied earlier in this tutorial.</li>
</ol> 
![](https://github.com/c-534/templates/blob/master/_img/servicenow_rest_message_new_edited.png)
The "Endpoint" you need to paste should be:
```
https://app.c-534.io/rest-json/URLSAFE_OF_YOUR_MICROSERVICE
```
<ol start=7>
<li>Now you can click "Submit" to save newly created REST message.</li>
</ol> 

Now you have everything configured in **ServiceNow**!

## Now you have completed all the required steps!
Now you can create a new Incident in **ServiceNow**, in a matter of couple of seconds you should see a new card created in **LeanKit**. If something went wrong don't hesitate and <a href="http://www.c-534.io/contact-us/" target="_blank">contact us</a>. We will be glad to give you a hand!