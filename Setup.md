# On systems running Linux

## Software requirement
### For all components
+ Python3 (Debian/Raspbian: ```sudo apt-get install python3```)
+ Python3-pip (Debian/Raspbian: ```sudo apt-get install python3-pip```)
+ Git (Debian/Raspbian: ```sudo apt-get install git```)
+ zlib1g-dev (Debian: ```sudo apt-get install zlib1g-dev```)
+ libxml2-dev (Debian: ```sudo apt-get install libxml2-dev ```)
+ libxslt-dev (Debian: ```sudo apt-get install libxslt-dev ```)


### For PID only
+ USB-modeswitch (Debian/Raspbian: ```sudo apt-get install usb-modeswitch```)
+ If you plan to run the PID without root privileges change the owner of the usb-device in usb-modeswitch rules (Debian/Raspbian/Arch: ```vi /lib/udev/rules.d/40-usb_modeswitch.rules```) Add ```OWNER="username"``` to the line starting with ```KERNEL=="ttyUSB*", OWNER="username", ATTRS.....```
+ Gammu in Version 1.34.0 or higher (Arch: ```sudo pacman -S gammu```, Debian/Raspbian: ```get the code and compile it: ```)

#### Compile Gammu 1.36.5 on Debain/Raspbian
+ ```sudo su```
+ ```apt-get install cmake```
+ ```wget "http://dl.cihar.com/gammu/releases/gammu-1.36.5.tar.bz2"```
+ ```tar -jxvf gammu-1.36.5.tar.bz2```
+ ```cd gammu-1.36.5/```
+ set the target installation directory: e.g.```./configure --prefix=/opt/gammu```
+ ```make```
+ ```make install```
+ add LD_LIBRARY_PATH to system  
```echo '/opt/gammu/lib' >> /etc/ld.so.conf.d/01-gammu.conf && ldconfig```


## Python3 PIP packages required
+ lxml (Debian/Raspbian: ```sudo pip-3<tab> --proxy http://<urlto_proxy>:<port> install lxml```
+ ws4py (Debian/Raspbian: ```sudo pip-3<tab> install ws4py```) Raspbain: Error at yield from self... is ok
+ pycrypto (Debian/Raspbian: ```sudo pip-3<tab> install pycrypto```)
+ cherrypy (Debian/Raspbian: ```sudo pip-3<tab> install cherrypy```)
+ ldap3 (Debian/Raspbian: ```sudo pip-3<tab> install ldap3```) Raspbain: Error at datachunk = u'butternut squash' ... is ok
+ python-gammu (Arch: ```pacman -S python-gammu```, Debian/Raspbian:  
```sudo su```  
```echo "export PATH=/opt/gammu/bin:$PATH" >> /root/.bashrc```  
```PKG_CONFIG_PATH=/opt/gammu/lib/pkgconfig pip-3.<tab> install python-gammu``` where ```/opt/gammu``` has to match the ```--prefix``` specified at compiling Gammu)

## Installing smsgateway software
+ To install the smsgateway software just git clone it:  
``` git clone https://github.com/n0r1sk/smsgateway.git```
+ Afterwards change the directory to the ```smsgateway``` folder. Inside you find the install-initd-systemd.py Python script. This script will install a Debian compatible System init script or a Systemd service unit. Run it with root privileges. (Debian/Raspbian/Arch: ```sudo ./install-initd-systemd.py```)
+ Verify the Gammu configuration [See the configuration help in the smsgateway wiki.](https://github.com/n0r1sk/smsgateway/wiki/Configuration)
+ After the installation you have to configure the smsgateway for your needs. At minimum you have to configure the ```modemlist``` key. In that case has to be set.  [See the configuration help in the smsgateway wiki.](https://github.com/n0r1sk/smsgateway/wiki/Configuration)  

## Starting the smsgateway software

After installation you can start the smsgateway software by using the ```smsgw.py``` Python script. You could run ```smsgw.py -h``` to show the help message:   
```
# ./smsgw.py
usage: smsgw.py [-h] module

SMS-Gateway start script.

positional arguments:
  module      module to start, one of wis.py, pis.py, pid.py

optional arguments:
  -h, --help  show this help message and exit
```  
Every SMS-Gateway module (WIS, PIS, PID) must be started on its own. To start all modules you can type:  
```
# ./smsgw.py wis.py
# ./smsgw.py pis.py
# ./smsgw.py pid.py
```

The software will run in the background. You have to kill the equivalent process via a manual kill.

### With System V init.d or Systemd

To install the SMS-Gateway as system service you can start the ```install-initd-systemd.py``` script. The script will guide you through the creation process of Debian compatible System V init.d scripts or general Systemd units.

After run, the script will provide additional information. For example a Systemd install run:  

```
# ./install-initd-systemd.py
Are you using Debin initd or general systemd (initd | systemd)? [systemd]?
Specify systemd service unit install directory or initd directory [/etc/systemd/system]:
Specify the the daemon user the smsgateway run with [smsgw]:
Which module should be installed (wis | pis | pid | all)? [all]:
To enable the service unit use:
	systemctl enable smsgw-wis.service
To start the service unit use:
	systemctl start smsgw-wis.service
To enable the service unit use:
	systemctl enable smsgw-pis.service
To start the service unit use:
	systemctl start smsgw-pis.service
To enable the service unit use:
	systemctl enable smsgw-pid.service
To start the service unit use:
	systemctl start smsgw-pid.service
```

## Getting ready for production
+ Set your own encryption ```key``` for communication between the components. [TODO link]()
+ Set your own ```.pem``` for HTTPS communication files [TODO link]()