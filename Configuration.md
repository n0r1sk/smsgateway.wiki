Configuration documentation

# [DEFAULT]  
Each of these values can be overwritten in the specific sections below.  
* loglevel  
WARNING ...  
DEBUG ... 
* logdirectory  
Has to be an absolut path to the log directory. Fallback is the local log directory.
* logfile  
The file where the logs have to be written.
* logfiledaysback  
How many days the logfile should keep as history.
* key  
Communication key for data transfer encryption. Has to be the same key on every WiS/PiS/PiD.

# [db]  
General database settings.
* dbname  
The name for the SMS database.
* loglevel  
As in [DEFAULT] only for this section.
* logfile  
As in [DEFAULT] only for this section.
* dbttl  
Defines the time in seconds how long the SMS should be kept in database.

# [pis]
* loglevel
As in [DEFAULT] only for this section.
* logfile
As in [DEFAULT] only for this section.
* pisid
The ID of the P
* ipaddress
* port
* wisurllist
* retrywisurl
* retrywait
* maxwaitpid

# [pid]
* pidid
* loglevel
As in [DEFAULT] only for this section.
* logfile
As in [DEFAULT] only for this section.
* modemlist
```json
[
  {
    "modemid": "0043123456789",
    "regex": "(\\+43|\\+49|fallback)",
    "lbfactor": 1,
    "pin": "0815",
    "gammusection": 0,
    "ctryexitcode": "00",
    "modemname": "Room 1"
  },
  {
    "modemid": "0043987654321",
    "regex": "(\\+43)",
    "lbfactor": 2,
    "pin": null,
    "gammusection": 1,
    "ctryexitcode": "00",
    "modemname": "Room 2 use null for no pin"
  }
]
```
* pisurllist
* retrypisurl
* retrywait
* testmode

# [wis]
* password
* salt
* wisid
* ipaddress
* port
* loglevel
As in [DEFAULT] only for this section.
* logfile
As in [DEFAULT] only for this section.
* peers
* cleanupseconds
* ldapserver
* ldapbasedn
* ldapusers
