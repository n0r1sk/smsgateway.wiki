The PID component provides the following two features.
* Communication with PIS (websocket connection)
* Communication to the modem hardware ([python_gammu](http://wammu.eu/python-gammu/))

# Overview
A graphical overview of components involved...    
<img src="https://github.com/n0r1sk/smsgateway/wiki/images/smsgw_pid.png">

# Communication with PIS
On startup PID is initializing the connection to each modem out of _modemlist_. Modem communication is done with [python_gammu](http://wammu.eu/python-gammu/) library. If the initialization of at least one modem was successful PID will endless try to establish a websocket client connection to one of the configured PIS. For communication between PID and PIS we use a encrypted JSON structure, called _protocol_ in the following.  
Whenever a connection is established to a PIS the protocol action _register_ giving the modemlist and the protocol version is send. If the registration status is _registered_ a heartbeat thread is initialized.  
A heartbeat is send every 30 seconds for each modem successfully registered. The heartbeat is stopped whenever the websocket connection is closed by PIS or the return code is not 200 (the http response code from PIS when calling WIS heartbeat). In that case the websocket connection is closed by PID. PID is then retrying to connect a PIS.  
The following actions are supported by the protocol on PID.

## Provides action _register_
This action is for taking the registration response from PIS. When the PID was able to register dem modems at as WIS. A heartbeat thread is initialized.

## Provides action _heartbeat_
This action is for taking the heartbeat response from PIS. On connection problems PID will close the connection to PID and is retrying to connect a PIS.

## Provides action _sendsms_
In here one SMS message is taken from PID and forwarded to the modem. The status for the SMS message send request is given back to PID, with action _status_. See also communication to the modem hardware below.  
In a distributed environment it may happen that PID is not connected to the primary PIS (first entry in _pisurllist_ configuration value). In that case PID is checking if the primary PIS is back and will reconnect to it if 5 minutes are passed since the last SMS message was sent.

# Communication to the modem hardware
We decided to use the [python_gammu](http://wammu.eu/python-gammu/) library wrapping [gammu](http://wammu.eu/) as there is a wide range of supported modems. Use any modem that has [sms feature supported](http://wammu.eu/phones/search/?q=&feature=sms&submit=Search).  
The modem is initialized at startup persiting the connection to the modem and the country exit code. If a PIN is required it is set. After that the modem is ready to send SMS messages.  
When a new SMS message arrives for sending the code checks if the _content_ is Unicode or ASCII text. Depending on the content type and its length a simple text message or a concatenated, multi part message is send.  
The modems country exit code is always added to the the target _mobile_ number. If given first the leading '+' sign was trimmed.

# Configuration
For a quick run on a single host environment you have to check the gammu configuration and set the _modemlist_ in the smsgw configuration. [See the configuration help in the smsgateway wiki.](https://github.com/n0r1sk/smsgateway/wiki/Configuration)
