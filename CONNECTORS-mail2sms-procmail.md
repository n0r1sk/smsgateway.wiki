# Mail2SMS - Procmail - Connector
This connector provides a simple procmailrc filter and an appropriate Python3 script that process the incoming data.

## procmailrc
The procmailrc file is the procmail filter. It will forward all incoming e-Mail to the Python script that is configured here.  
You **must** change ```/path/to/procmail3.py``` to the absolute path where the procmail3.py script resides.