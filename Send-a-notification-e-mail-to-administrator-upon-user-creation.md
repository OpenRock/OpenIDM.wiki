First of all, we have to ensure that org.forgerock.openidm.workflow is active. You can do this by following this page: [Setting Up Activiti](http://openidm.forgerock.org/doc/webhelp/integrators-guide/setting-up-activiti.html). As you can read, workflow definitions are under **_openidm_folder/workflow_**. 

At this point you can configure the activiti module. You can follow this page, [Configuring Activiti Engine](http://openidm.forgerock.org/doc/webhelp/integrators-guide/configuring-activiti-engine.html), in order to see  different settings. The main configuration file is _**conf/workflow.json**_; in my case, I'm using a local definition of workflow that use _localhost_ as mail server, so I leaved this file untouched. If you want to configure a specific mail server without authentication, you can encounter some problems.

It's important to say that this task can be performed at most in two step:
* add a new activiti workflow process enriching the existing definition, or creating a new one.
* activate this new process after the user creation, if it isn't done automatically.

In this example I created a new activiti definition, that only contains the EmailNotification. I assume that it can be embedded also in an existing definition, that can be activated manually or automatically. Let's go in more detail.

* **Add your behaviour inside workflow definition**<br>
Here you have to create a new workflow process under **workflow/** folder. You can follow the instructions specified in this page, [Activiti Email Notification](http://openidm.forgerock.org/doc/bootstrap/integrators-guide/#example-activiti-email-notification-flow). In this case you have to copy only workflow definition.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions
 xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xmlns:activiti="http://activiti.org/bpmn"
 xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI"
 xmlns:omgdc="http://www.omg.org/spec/DD/20100524/DC"
 xmlns:omgdi="http://www.omg.org/spec/DD/20100524/DI"
 typeLanguage="http://www.w3.org/2001/XMLSchema"
 expressionLanguage="http://www.w3.org/1999/XPath"
 targetNamespace="http://www.activiti.org/test">
 <process id="EmailNotification" name="emailNotification">
   <documentation>Simple Email Notification Task</documentation>
   <startEvent id="startevent1" name="Start"></startEvent>
   <sequenceFlow id="flow1" name="" sourceRef="startevent1"
     targetRef="mailtask1"></sequenceFlow>
   <endEvent id="endevent1" name="End"></endEvent>
   <sequenceFlow id="flow2" name="" sourceRef="mailtask1"
     targetRef="endevent1"></sequenceFlow>
   <serviceTask id="mailtask1" name="Email Notification"
     activiti:type="mail">
     <extensionElements>
       <activiti:field name="to" expression="${toEmail}"
       ></activiti:field>
       <activiti:field name="from" expression="${fromSender}"
       ></activiti:field>
       <activiti:field name="subject" expression="Simple Email Notification"
       ></activiti:field>
       <activiti:field name="text">
         <activiti:expression><![CDATA[Here is a simple Email Notification
         from ${fromSender}.]]></activiti:expression>
       </activiti:field>
     </extensionElements>
   </serviceTask>
 </process>
 <bpmndi:BPMNDiagram id="BPMNDiagram_EmailNotification">
   <bpmndi:BPMNPlane bpmnElement="EmailNotification"
     id="BPMNPlane_EmailNotification">
     <bpmndi:BPMNShape bpmnElement="startevent1" id="BPMNShape_startevent1">
       <omgdc:Bounds height="35" width="35" x="170" y="250"></omgdc:Bounds>
     </bpmndi:BPMNShape>
     <bpmndi:BPMNShape bpmnElement="endevent1" id="BPMNShape_endevent1">
       <omgdc:Bounds height="35" width="35" x="410" y="250"></omgdc:Bounds>
     </bpmndi:BPMNShape>
     <bpmndi:BPMNShape bpmnElement="mailtask1" id="BPMNShape_mailtask1">
       <omgdc:Bounds height="55" width="105" x="250" y="240"></omgdc:Bounds>
     </bpmndi:BPMNShape>
     <bpmndi:BPMNEdge bpmnElement="flow1" id="BPMNEdge_flow1">
       <omgdi:waypoint x="205" y="267"></omgdi:waypoint>
       <omgdi:waypoint x="250" y="267"></omgdi:waypoint>
     </bpmndi:BPMNEdge>
     <bpmndi:BPMNEdge bpmnElement="flow2" id="BPMNEdge_flow2">
       <omgdi:waypoint x="355" y="267"></omgdi:waypoint>
       <omgdi:waypoint x="410" y="267"></omgdi:waypoint>
     </bpmndi:BPMNEdge>
   </bpmndi:BPMNPlane>
 </bpmndi:BPMNDiagram>
</definitions>
```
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