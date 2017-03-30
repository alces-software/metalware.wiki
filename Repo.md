## Overview  
Manage git repositories which contain config an template files. On installation, metalware will install the [default](https://github.com/alces-software/metalware-default) repository. All repositories are installed into:  
`/var/lib/metalware/repos/<name>`

As these are git repositories, they can be managed using git CLI. Manually cloned repositories (in the `repos` directory) can also be managed by metalware.

**Command:** `metal repo`
## Usage
Repo usage can be obtained by `metal repo --help`
```
metal repo [OPTIONS]

  --help, -h:
    Show usage

  --verbose, -v:
    Be more verbose

  -n, --name:
    Name of the repository in file structure

  -r, --url:
    URL to remote repository

  -c, --clone:
    Clones the repo form the URL

  -l, --list:
    Lists the repositories

  -u, --update:
    Updates the local repository to match remote

  -f, --force:
    Force the command to take place. May delete existing directories
```
### Name (`-n`)
The name of the repo as it appears in the `metalware/repos` directory (when required)

### URL (`-r`)
The URL to the remote repository (when required)

### Clone (`-c`)
Clones the git repository into the file structure. Requires `-n` which specifies the name of the repository and `-r` for the remote URL. An error will occur if a repository with the same name already exists. The force option `-f` can be used to override this error.

### List (`-l`)
Lists all the repositories and their URL's. Also performs checks if the directory is a git repo and whether the remote URL can be accessed. 

### Update (`-u`)
Does a hard reset of the repository so that it matches the remote. Unstaged or commit changes will cause an error. Use the force option to ignore the error. The changes will be lost.

### Force (`-f`)
Force the action to proceed even if it previously caused and error. 