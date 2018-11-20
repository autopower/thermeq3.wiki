## What is thermeq3?
Boiler actor device for [ELV/EQ-3](http://www.eq-3.de/) [MAX! cube](http://www.eq-3.de/max-heizungssteuerung-produktdetail-kopie/items/bc-lgw-o-tw.html). Monitors radiators with MAX! eTRVs, so that the boiler will fire up when any radiator calls for heat. You will need a boiler with switched heat via wire, ie. an external thermostat. thermeq3 will replace that thermostat. Designed to run on Arduino Yún and Raspberry Pi.
[How it works?](https://github.com/autopower/thermeq3/wiki/How-it-works)

thermeq3 features:
* switching DHW/Boiler according to valve position, you can set how many valves must be opened for how many %, or sum of the all valves in house to switch on DHW/Boiler
* [profiles](https://github.com/autopower/thermeq3/wiki/Profiles) to choose right control values based on time or external temperature
* check for open windows and start heating after safe time to eliminate "panic" heating after forced ventilation
* any event on MAX! cube tracked down to log file
* notifies owner about opened windows after defined period, this period is automatically set according to external temperature
* owner [can set various intervals](https://github.com/autopower/thermeq3/wiki/Modyfing-thermeq3) for any important value
* autoupdate from github
* simple self [diagnostics](https://github.com/autopower/thermeq3/wiki/Diagnostics-and-debug)
* can be remote controlled via standard yún features (http/https)
* daily summary
* simple html status on user selectable port (via uhttpd)
