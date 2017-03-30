## Overview  
Automatically detect booting nodes and update infrastructure database with detected information

**Command:** `metal scripts`
## Usage
Scripts usage can be obtained by `metal scripts --help`
```
metal hunter [OPTIONS]

  --help, -h:
    Show usage

  --verbose, -v:
    Be more verbose

  --interface, -i:
    Specify local interface on which to sniff [eth0]

  --identifier, -n:
    Specify default root of identifier for detected machines [node]

  --length, -l:
    Specify numeric sequence length for detected machines

  --start, -s:
    Specify start integer for detected machines

  --update-dhcp:
    Adds/updates the entry in dhcpd.hosts while hunting for mac addresses

  -j, --additional-parameters:
    JSON string containing additional templating parameters

  --template:
    Specify which template file for updating dhcpd.hosts [dhcp.erb]

  --template-options:
    Display the templating parameters
```
### Interface (`-i`)
Specify which network interface to listen to.

### Identifier (`-n`)
Specify the default name (e.g. node, slave, etc ) to give the nodes as they are detected.

### Start, Length (`-s`, `-l`)
Start, `-s`, specifies the number to give the first node detected/ where to start counting from. The length specifies how many characters to display the number (base10) with. Smaller numbers will be padded with leading '0' characters. 

### Update DHCP (`--update-dhcp`)
When a node is detected, it's old entry (according to the MAC address) is removed from `/etc/dhcp/dhcpd.hosts` and replaced with the rendered template. The template options have no affect without `--update-dhcp`.

### Template and Options (`-t`, `--template-options`)
The template to be rendered by hunter is specified by `-t [<repo>::]<file>`. The repo flag is optional and the `default` repo is used when omitted. You do not need to specify the full path to the template if it is contained within a metalware repository (see [metal repo]()) nor the `.erb` extension. Other extensions are support but must be specified. Metalware will automatically search for the following templates and will use the first it finds.

1. `/var/lib/metalware/repos/<repo>/hunter/<file>`
1. `/var/lib/metalware/repos/<repo>/hunter/<file>.erb`
1. `<filename>`
1. `<filename>.erb`

The `--template-options` displays information on how the templater. It includes template file location (as above), the priority order for combining the keys, information on the YAML config and the default keys used by scripts.

### Additional Parameters (`-j`)
This is an optional `JSON` (string) input that will be directly passed to the template engine.