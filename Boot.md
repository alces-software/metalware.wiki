## Overview  
Boot is used to render boot templates and fully supports ERB markup. It also can be used to render `kickstart` and `script` templates. After rendering the templates it waits for the nodes to complete their boot cycle and then (by default) deletes the rendered script files. 

Note: Nodes report back by running a `curl` command to the metalware apache server. This curl is contained within the kickstart template. Without kickstart, boot sleeps until interrupted which then triggers the rendered files to be deleted. 

**Command:** `metal boot`
## Usage
Boot usage can be obtained by `metal boot --help`
```
metal boot <-n <node> | -g <group>> [-t [<repo>::]<template>] [OPTIONS]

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

  --kernelappendoptions:
    Specify value for kernel append in template. Check --template-options []

  -r, --repo:
    Specifies a repo to use for all templates. Is overridden by <repo>:: flag

  -t, --template:
    Specify template [install.erb]

  -p, --permanent:
    Causes the pxe and kickstart files remain after completion

  --template-options:
    Show templating options

  -k, --kickstart:
    Renders the kickstart template if include. Deletes the file at the end

  -s, --scripts:
    Renders script templates, saved in default location. Format: comma separated string

  -x, --dry-run:
    Prints the template output without modifying files
```
### Node Name or Group (`-n`, `-g`)
The node to render the template for is specified by `-n <node>` option. Alternatively `-g <group>` option specifies a group of nodes (defined in the genders files) to run the command over. Running boot with both options will produce an error.

### Template and Options (`-t`, `--template-options`)
The boot template to be rendered is specified by `-t [<repo>::]<file>`. The repo flag is optional and the `default` repo is used when omitted. You do not need to specify the full path to the template if it is contained within a metalware repository (see [metal repo]()) nor the `.erb` extension. Other extensions are support but must be specified. If no template is specified, the default `install.erb` template is used. Metalware will automatically search for the following templates and will use the first it finds.

1. `/var/lib/metalware/repos/<repo>/boot/<file>`
1. `/var/lib/metalware/repos/<repo>/boot/<file>.erb`
1. `<filename>`
1. `<filename>.erb`

The `--template-options` displays information on how the templater operates. It includes template file location (as above), the priority order for combining the keys, information on the YAML config and the default keys used by kickstart.

### Kickstart and Scripts (`-k`, `-s`)
Similar to the `-t` option. However instead of rendering the boot template, `-k` specifies kickstart templates and `-s` renders script templates. They both support the repoing system and by default save in the locations defined in [kickstart](https://github.com/alces-software/metalware/wiki/Kickstart) and [scripts](https://github.com/alces-software/metalware/wiki/Scripts). The scripts option supports rendering of multiple templates via a comma separate string of values. NOTE: kickstart and boot options (`-k` and `-t`) do not support multiple templates. No templates will be rendered if the options are not specified.

### Repo (`-r`)
Changes the default repository to be used with all `-t`, `-k` and, `-s` templates. Is still overridden by the `<repo>::` flag included with the template name.

### Permanent boot (`-p`)
In permanent boot mode, the rendered templates are not deleted when a node finishes it's boot nor on interrupt. Instead of deleting the files it rerenders and replaces the boot template with <nobr>`firstboot = false`</nobr>. The default save locations also switch to:

Kickstart:  `/var/www/metalware/ks/<filename>`  
Scripts: `/var/www/metalware/scripts/<nodename>/<filename>`

NOTE: By default, `firstboot = true` is provided to all templates when they are rendered.

### Kernel Append (`--kernelappendoptions`)
Specifies the value to replace the following ERB tag with with: `<%= kernelappendoptions %>`

### Additional Parameters (`-j`)
This is an optional `JSON` (string) input that will be directly passed to the template engine.

### Dry Run (`-x`)
Does not create nor modify any files. Instead forces the output of the templater to be printed to the screen.