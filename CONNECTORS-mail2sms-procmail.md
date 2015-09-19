# Mail2SMS - Procmail - Connector
This connector provides a simple procmailrc filter and an appropriate Python3 script that process the incoming e-Mail data to send it to the SMS-Gateway.  

**Currently only the SUBJECT ist passed to the SMS-Gateway!**

## procmailrc
The procmailrc file is the procmail filter. It will forward all incoming e-Mail to the Python script that is configured here.  
You **must** change ```/path/to/procmail3.py``` to the absolute path where the procmail3.py script resides.

## procmail3.conf
You have to specify all parameters. No default values are provided.
* loglevel  
Specify the loglevel. Use ```DEBUG``` to know whats going on.   
```loglevel = DEBUG```

## procmail3.py
This is the Python script you are pointing to from the procmailrc filter. Basically you not need to change anything here.