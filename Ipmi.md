## Overview  
Used to run ipmitool commands on the nodes

**Command:** `metal each`
## Usage
Each usage can be obtained by `metal ipmi --help`
```
usage: alces ipmi [-g] <name> -c <command>
  options:
    -g specify genders node group
    -c specify ipmi command
  parameters:
    <name> node name or genders group name
```
### Group (`-g`)
Specifies the group according to that listed in the genders file. Otherwise runs on a single node

### Command (`c`)
Specifies the ipmitool command to run. Do not include `ipmitool` in the command string. Only include the command as described in `ipmitool -h`