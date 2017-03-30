## Overview  
Each is used to run a bash command over all the nodes within a gender group

**Command:** `metal each`
## Usage
Each usage can be obtained by `metal each --help`
```
usage: metal each -g <gender> -c <command>
  options:
    -g specify gender nodes groups
    -c specify command to be used by the iterator
  parameters:
    <gender> node name or gender name
    <command> string containing the command
  command variables:
    %node% is replaced with the specific node name
    %index% is replaced with the index number of the loop
```
### Group (`-g`)
Specifies the group according to that listed in the genders file. 

### Command (`c`)
Specifies the bash command and all input arguments to run over all the nodes. `%node%` is replaced by the node name and `%index%` is replaced by the index according to the order the nodes appear in the group.