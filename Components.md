The smsgateway consists of three components. These components can be run on the same hardware or on multiple boxes. The components allow you to scale the software up to your needs.

# Overview
A graphical overview of the used components described below.    
<img src="https://github.com/n0r1sk/smsgateway/wiki/images/smsgw_dia.png" width=400px>  

# WIS component
The WIS component serves the rest based web interfaces and the user frontend for sms research.

# PIS component
The PIS component is the middleware that holds an asyncronous connection to the WIS component and a websocket open connection to the PID.

# PID component
The PID component provides the communication to the modem hardware and the communication to the PIS component.