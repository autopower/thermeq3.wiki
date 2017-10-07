# Modyfing thermeq3
## Variables in bridge
You can access variables by using standard yún bridge: `http://arduino.local/data/get/<variable_name>`
* `devname` = device name
* `error` = errors since last status reports
* `status` = status of device (heating, idle, starting, error)
* `totalerrs` = total errors from start
* `valve_pos` = see above
* `total_switch` = sum of valve positions, no matter how many valves are in house
* `interval` = see above
* `heattime` = total heat time from start, in seconds
* `command` = please take a look below
* `ignored` = hard ignored valves, which are ignored until 31/Dec/2030
If you want change some values when nsm.py is running, just browse to `http://arduino.ip/data/put/interval/<your value>` 
to change 'interval' setting. E.g. if your browse to `http://arduino.ip/data/put/valve_pos/<your value>`  
you can change valve_pos value (e.g. how many % must be valve opened).

## Commands
You can send command for thermeq by using standard yún bridge: `http://arduino.local/data/put/cmd/<command>`.  
### Quit thermeq3
`quit` quits application

### Reinit thermeq3 or bridge
`init` reinits python app
`rebridge` reloads bridge file

### Control logging verbosity
`log_debug` turns on logging on debug level
`log_info` turns on loggin on info level (default)

### Mute warning for specific device
`mute:<device_id>` mutes warning for defined interval, please add device ID, e.g. `mute:FF00FF`

### Remove valve from ignored/adjusted valvec
`adjust:<device_id>` mutes warning for defined interval, please add device ID, e.g. `adjust:FF00FF` 

### Send mail report
`mail` sends status report via predefined mail.

### Control values or status
`uptime` updates uptime value.
`updatetime` updates uptime and heat time
`led` turns on or off heating LED (according to current heat status)

### Check for upgrade
`upgrade` checks for upgrade, and if new version is available, automatically upgrades thermeq3.