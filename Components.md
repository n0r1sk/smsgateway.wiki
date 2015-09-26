The smsgateway consists of three components. These components can be run on the same hardware or on multiple boxes. The components allow you to scale the software up to your needs. You can even run it on [Rasperry Pi](https://www.raspberrypi.org/)!

<img src="https://github.com/n0r1sk/smsgateway/wiki/images/scalable.png">

# Overview
A graphical overview of the used components described below.    
<img src="https://github.com/n0r1sk/smsgateway/wiki/images/smsgw_dia.png">

# Cooperation and workflow of the components
Togheter the three components build an unit, regardless if you are installing all components on one host, you distribute them over multiple hosts or you distribute multiple components over multiple hosts.

In a typical setup a USB modem stick is connected to an instance which is running the PID component. On PID startup the PID software will first connect to the USB modem and then send the modem information to a reachable PIS. This connection is based upon web socket technology.  

This PIS will try to register the modem on a reachable WIS server. In this step the PIS will create an UUID for this specific modem. If this process is successful the PIS will send the UUID to the PID and the PID will start to send heartbeats through the PIS server to the WIS server.  

The WIS server holds the modem information including additional informations like PIS URL in a memory based SQlite database. This information is called _routing-information_. This routing information is then distributed through a [RIP](https://en.wikipedia.org/wiki/Routing_Information_Protocol) like protocol. After the information is distributed every WIS knows about all currently available modems and it`s hosting PIS.

At this point the system startup is complete and the WIS component can receive new SMS text messages to send. If a SMS message is received it will be stored inside a SQlite file database. The submitter of the SMS will already get a success message if a matching modem to deliver the SMS message is found in the _routing-information_. A watchdog is triggered on WIS and the SMS message is send to a direct connected PIS or is routed to the next WIS to get send over the connected PIS there. A PIS is always connected to exactly one WIS server. The PIS is forwarding the send request to the PID, which finally sends the SMS message.

In a larger setup you will have more PID instances than PIS instances and more PIS instances than WIS instances.

# WIS component
The WIS component serves the REST based web interfaces and the user frontend for sms research. You can read about the [WIS component here](https://github.com/n0r1sk/smsgateway/wiki/WIS-about).

# PIS component
The PIS component is the middleware that holds an asyncronous connection to the WIS component and a websocket connection to the PID. You can read about the [PIS component here](https://github.com/n0r1sk/smsgateway/wiki/PIS-about).

# PID component
The PID component provides the communication to the modem hardware and the communication to the PIS component. You can read about the [PID component here](https://github.com/n0r1sk/smsgateway/wiki/PID-about).
