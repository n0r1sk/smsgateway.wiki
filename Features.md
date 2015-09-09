The smsgateway is a software that allows you to send SMS messages through an web interface. The predecessor of this sofware was also called smsgateway but it was based on JAVA programming language and for the modems we used expensive Multitech Multimodems (> 400€ / piece).  

Beside the relative modem costs the first version of the smsgateway lacked some features. For example it was not possible to blindly call the web interface to get the SMS send because you had to know whitch smsgateways server provided which sms for the mobilenumber you wanted the SMS send to. There was no business logic. And of course we only supported Multitech Multimodems. Beside this we were only able to send ASCII based text.

Now this new version of the smsgateway has a lot of additional features and functions.

+ The whole software is programmed in Python
+ Documentation is better
+ Only local SQLite (integreated) is used
+ The modem information, called routing information, is transfered between the WIS server with a RIP based algorithm
+ Retriev all SMS information from all WIS servers in routing through any WIS server
+ Full UTF-8 support of SMS text including multiline
+ No need to know which modem is the responsible for which country exit code on REST usage
+ Encrypted server to server communication
+ Loadbalancing of the REST interface through Apache httpd reverse proxy possible
+ Scalability and availability
+ Use any modem that is supported by the [gammu library](http://wammu.eu/)