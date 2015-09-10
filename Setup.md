To install the smsgateway software just git clone it:  
``` git clone https://github.com/n0r1sk/smsgateway.git```

Afterwards change the directory to the smsgateway folder. Inside you find the install-initd-systemd.py Python script. This script will install a Debian compatible SystemV init script or a Systemd service unit.  

The script must be run with root previledges, eg. sudo.  

After the installation you must configure the smsgateway for your needs. [See the configuration help in the smsgateway wiki.](https://github.com/n0r1sk/smsgateway/wiki/Configuration)