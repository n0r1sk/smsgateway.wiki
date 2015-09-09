The smsgateway is a software that allows you to send SMS messages through an web interface. The predecessor of this sofware was also called smsgateway but it was based on JAVA programming language and for the modems we used expensive Multitech Multimodems (> 400€ / piece).  

Beside the relative modem costs the first version of the smsgateway lacked some features. For example it was not possible to blindly call the web interface to get the SMS send because you had to know whitch smsgateways server provided which sms for the mobilenumber you wanted the SMS send to. There was no business logic. And of corse we only supported Multitech Multimodems.

This new version of the smsgateway now has a lot of additional features and functions.

+ The whole software is programmed in Python
+ Documentation is better
+ Only local SQLite (integreated) is used
+ 