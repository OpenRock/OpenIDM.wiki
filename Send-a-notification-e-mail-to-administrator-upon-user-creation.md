First of all, we have to ensure that org.forgerock.openidm.workflow is active. You can do this by following this page: [Setting Up Activiti](http://openidm.forgerock.org/doc/webhelp/integrators-guide/setting-up-activiti.html). As you can read, workflow definitions are under **_openidm_folder/workflow_**. 

At this point you can configure the activiti module. You can follow this page, [Configuring Activiti Engine](http://openidm.forgerock.org/doc/webhelp/integrators-guide/configuring-activiti-engine.html), in order to see  different settings. The main configuration file is _**conf/workflow.json**_; in my case, I'm using a local definition of workflow that use _localhost_ as mail server, so I leaved this file untouched. If you want to configure a specific mail server without authentication, you can encounter some problems.

Now we are ready to inject the custom behaviour. This process is composed by three main steps: you can follow them in any order. 

* **Add a postCreate behaviour**. <br>
You can do this by adding the following lines in **_conf/managed.json_**<br>
```javascript
"objects" : [
        {
            "name" : "user",
		...
                "file" : "ui/onDelete-user-cleanup.js"
            },
            "postCreate" : {
                "type" : "text/javascript",
                "file" : "script/triggerEmailNotification.js"
            },
            "properties" : [
		...
```
* **Define a script behaviour**<br>
Create a new file **_script/triggerEmailNotification.js_** containing workflow invokation:
```javascript
/*
 * Calling 'EmailNotification' workflow
 */

var params = {
 "_key" : "EmailNotification",
 "fromSender" : "noreply@openidm",
 "toEmail" : object.mail
};

openidm.create('workflow/processinstance', null, params);
```
As you can see, there is a variable `object` containing created user.

* **Add your behaviour inside workflow definition**<br>
As we said previously, we have to add email notification into the workflow definition. This can be done in two different way: 
    1. define a new separate process,
    1. add it to an available process.

In the first case you have to create a new workflow process under **workflow/** folder. You can follow the instructions specified in this page, [Activiti Email Notification](http://openidm.forgerock.org/doc/webhelp/integrators-guide/example-activiti-email-notification-flow.html). In this case you have to copy only workflow definition.

In the second case, things become more complicated


