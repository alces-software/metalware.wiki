## Overview  
Power is used to determine and perform power commands over a node or group

**Command:** `metal power` or `power`
## Usage
Each usage can be obtained by `metal power --help`
```
usage: alces power [-g] <name> <command>
  options:
    -g specify genders node group
  parameters:
    <name> node name or genders group name
    <command> ipmi command:
      on     - power on
      off    - power off
      status - power status
      locate - locate light on
      locateoff - locate light off
      cycle  - power cycle
      reset  - warm reset
```
### Group (`-g`)
Specifies the group according to that listed in the genders file. 

### on
Turns the node on. Will return display `OK` if the command succeeds regardless if the node was on or off beforehand. Otherwise returns `FAIL`.

### off
Turns the node off. Will return display `OK` if the command succeeds regardless if the node was on or off beforehand. Otherwise returns `FAIL`.

### status
Displays if the node is `ON` or `OFF`. Displays 'FAIL' if a connection could not be established.

### reset
Reboots the machine. Displays `OK` if successful else `FAIL`. Will fail if the node is off.

### cycle
Reboots the machine and completely turns off the power. Returns `OK` if successful else `FAIL`

### locate
Turns the node's locate light on

### locateoff
Turnds the node's locate light off