bridge file contains `system_status` keyword.
* "system_status": {
  * "<room_name>": {
    * "<device_id>": [
      * "<device_name>",
      * "<valve_position>",
      * "<set_temperature>",
      * "<actual_temperature>",
      * "<is_valve_counted_as_heating[0:1]>",
      * "<ignored_until>",
      * "<valve_status_byte>"
    * ]
  * }
* }

<valve_status_byte> is byte 0x06 from [L response](https://github.com/Bouni/max-cube-protocol/blob/master/L-Message.md)