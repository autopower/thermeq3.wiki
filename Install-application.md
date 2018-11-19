Access yún via ssh (e.g. Windows users can use putty)
* Install `thermeq3` typing:
  * Yún Rev1 and Rev2: `wget --no-check-certificate --quiet -O /root/install.sh https://raw.githubusercontent.com/autopower/thermeq3/master/install/current/install.sh;chmod +x /root/install.sh`  
  * RPi: `wget --no-check-certificate --quiet -O /home/pi/install.sh https://raw.githubusercontent.com/autopower/thermeq3/master/install/RPi/install.sh;chmod +x /home/pi/install.sh`
* Run the installer script: 
  * Yún: `/root/install.sh <your installation name>`
  * RPi: `/home/pi/install.sh <your installation name>`
* You'll need SMTP server details and [Open Weather Map API key](http://openweathermap.org/appid) (sign-up is free).

Example: `./install.sh boilerstarter`, this `boilerstarter` name will be used as device name

If you want test new universal installer, please follow these steps:
* get the install script:
  * Yún: `wget --no-check-certificate --quiet -O /root/install.sh https://raw.githubusercontent.com/autopower/thermeq3/master/install/current/uni_install.sh;chmod +x /root/install.sh`
  * RPi: `wget --no-check-certificate --quiet -O /home/pi/install.sh https://raw.githubusercontent.com/autopower/thermeq3/master/install/current/uni_install.sh;chmod +x /home/pi/install.sh`
* Run the installer script: 
  * Yún: `/root/install.sh <your installation name>`
  * RPi: `/home/pi/install.sh <your installation name>`
 
## Upgrade application on yún
* `wget --no-check-certificate --quiet -O /root/upgrade.sh https://raw.githubusercontent.com/autopower/thermeq3/master/install/current/upgrade.sh;chmod +x /root/upgrade.sh`
* Run upgrade script: `/root/upgrade.sh`

## I want to install latest working alpha version
Just use `wget --no-check-certificate --quiet -O /root/upgrade.sh https://raw.githubusercontent.com/autopower/thermeq3/master/install/alpha/upgrade.sh;chmod +x /root/upgrade.sh`
