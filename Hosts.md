## Overview  
Hosts renders hosts files (using ERB) and appends them to `/etc/hosts`. 

**Command:** `metal hosts`
## Usage
Hosts usage can be obtained by `metal hosts --help`
```
metal hosts -a <-n <node> | -g <group>> [-t [<repo>::]<template>] [OPTIONS]

  --help, -h:
    Show usage

  --verbose, -v:
    Be more verbose

  -n, --node-name:
    Node name to be modified

  -g, --node-group:
    Node group to be modified, overrides --node-name

  -a, --add:
    Adds a new entry to /etc/hosts

  -j, --additional-parameters:
    JSON string containing additional templating parameters

  -t, --template:
    Template file to be used [compute.erb]

  --template-options:
    Show templating options

  -x, --dry-run:
    Prints the template output without modifying files
```
### Add (`-a`)
Currently hosts only supports appending the results to `/etc/hosts` which is denoted by the `-a` flag. **REQUIRED**

### Node Name or Group (`-n`, `-g`)
The node to render the template for can be specified by `-n <node>` option. Alternatively `-g <group>` option can be used to specify a group to run the command over according to the genders file. Running hosts with both options will produce an error.

### Template and Options (`-t`, `--template-options`)
The template to be rendered by hosts is specified by `-t [<repo>::]<file>`. The repo flag is optional and the `default` repo is used when omitted. You do not need to specify the full path to the template if it is contained within a metalware repository (see [metal repo]()) nor the `.erb` extension. Other extensions are support but must be specified. Metalware will automatically search for the following templates and will use the first it finds.

1. `/var/lib/metalware/repos/<repo>/hosts/<file>`
1. `/var/lib/metalware/repos/<repo>/hosts/<file>.erb`
1. `<filename>`
1. `<filename>.erb`

The `--template-options` displays information on how the templater operates. It includes template file location (as above), the priority order for combining the keys, information on the YAML config and the default keys used by hosts.

### Additional Parameters (`-j`)
This is an optional `JSON` (string) input that will be directly passed to the template engine.

### Dry Run (`-x`)
Does not create nor modify any files. Instead forces the output of the templater to be printed to the screen.