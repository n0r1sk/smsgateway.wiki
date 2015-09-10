# URL based interface
The described method here is provided for compatibility reasons with smsgateway 1.0. In the future we will add an JSON based rest interface in addition.

This interface has limited capabilities in terms of response codes and functions.

To send a SMS message use the following example:  

## URL
    [GET | POST] http://wis-server-address:port/smsgateway/sendsms?content=<CONTENT>&priority=<PRIORITY>&mobile=<MOBILE>&appid=<APPID>

After sending your request you could receive one of the following answers:
## Success
```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes'?>
<SmsSendReturn>
  <returnCode>SUC0001</returnCode>
</SmsSendReturn>
```
## Error  
```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes'?>
<SmsSendReturn>
  <returnCode>ERR0001</returnCode>
</SmsSendReturn>
```
## Parameter description

# JSON based interface
TBD.
