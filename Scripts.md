## Overview  
Scripts is used to render script templates and fullly supports ERB markup. 

**Command:** `metal scripts`
## Usage
Scripts usage can be obtained by `metal scripts --help`
```
metal scripts -n <node> | -g <group> [-t [<repo>::]<template>[,...] ] [OPTIONS]

  --help, -h:
    Show usage

  --verbose, -v:
    Be more verbose

  -n, --node-name:
    Node name to be modified

  -g, --node-group:
    Specify a gender group to run over

  -j, --additional-parameters:
    JSON string containing additional templating parameters

  --save-location:
    File to save the rendered template in. NOTE: only replaces <%= nodename %>
    [/var/lib/metalware/rendered/scripts/<%= nodename %>]

  -t, --template:
    Template file to be used [empty.erb]

  --template-options:
    Show templating options

  -x, --dry-run:
    Prints the template output without modifying files
```
### Node Name or Group (`-n`, `-g`)
The node to render the template for can be specified by `-n <node>` option. Alternatively `-g <group>` option can be used to specify a group to run the command over according to the genders file. Scripts requires one xor the other. 

### Template and Options (`-t`, `--template-options`)
The template to be rendered by scripts is specified by `-t [<repo>::]<file>`. The repo flag is optional and the `default` repo is used when omitted. You do not need to specify the full path to the template if it is contained within a metalware repository (see [metal repo]()) nor the `.erb` extension. Other extensions are support but must be specified. Metalware will automatically search for the following templates and will use the first it finds.

1. `/var/lib/metalware/repos/<repo>/scripts/<file>`
1. `/var/lib/metalware/repos/<repo>/scripts/<file>.erb`
1. `<filename>`
1. `<filename>.erb`

The `--template-options` displays information on how the templater. It includes template file location (as above), the priority order for combining the keys, information on the YAML config and the default keys used by scripts.

### Save Location (`--save-location`)
The rendered file is saved in the location specified by `--save-location <path>`. The save filename is the same as the templates (the `.erb` is always stripped). Other file extensions are preserved as part of the filename. Scripts will replace the nodename ERB tag anywhere in the file name/ path (other tags are not supported). The save file is: 
`/var/lib/metalware/rendered/scripts/<%= nodename %>/<template>`

### Additional Parameters (`-j`)
This is an optional `JSON` (string) input that will be directly passed to the template engine.