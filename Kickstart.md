## Overview  
Kickstart is used to render kickstart templates and full supports ERB markup. 

**Command:** `metal kickstart`
## Usage
Kickstart usage can be obtained by `metal kickstart --help`
```
metal kickstart [-n <node> | -g <group>] [-t [<repo>::]<template>] [OPTIONS]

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

  -t, --template:
    Template file to be used [compute.erb]

  --save-append:
    String to append to end of save file []

  --save-location:
    File to save the rendered template in [/var/lib/metalware/rendered/ks/]

  --template-options:
    Show templating options

  -x, --dry-run:
    Prints the template output without modifying files
```
### Node Name or Group (`-n`, `-g`)
The node to render the template for can be specified by `-n <node>` option. Alternatively `-g <group>` option can be used to specify a group to run the command over according to the genders file. Kickstart does not require a node nor group to run. Running kickstart with both options will produce an error.

### Template and Options (`-t`, `--template-options`)
The template to be rendered by kickstart is specified by `-t [<repo>::]<file>`. The repo flag is optional and the `default` repo is used when omitted. You do not need to specify the full path to the template if it is contained within a metalware repository (see [metal repo]()) nor the `.erb` extension. Other extensions are support but must be specified. Metalware will automatically search for the following templates and will use the first it finds.

1. `/var/lib/metalware/repos/<repo>/kickstart/<file>`
1. `/var/lib/metalware/repos/<repo>/kickstart/<file>.erb`
1. `<filename>`
1. `<filename>.erb`

The `--template-options` displays information on how the templater operates. It includes template file location (as above), the priority order for combining the keys, information on the YAML config and the default keys used by kickstart.

### Save Location and Append (`--save-location`, `--save-append`)
The rendered file is saved in the location specified by `--save-location <path>`. The save filename is the same as the templates (the `.erb` is always stripped). `--save-append <append>` option allows for additional text to be appended to the filename. The default save path and filename becomes:
`/var/lib/metalware/rendered/ks/<template><append>`

### Additional Parameters (`-j`)
This is an optional `JSON` (string) input that will be directly passed to the template engine.

### Dry Run (`-x`)
Does not create nor modify any files. Instead forces the output of the templater to be printed to the screen.