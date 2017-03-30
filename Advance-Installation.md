Additional environment variables may be set to influence the installation process.

### Build from upstream source

Set the `alces_SOURCE` variable to indicate that you want to build from upstream source code rather than installing prebuilt binaries for your distribution.  Choose `fresh` to download and build components from upstream sources, or `dist` to use prebuilt binaries downloaded on Amazon S3.
   
```bash
export alces_SOURCE=fresh
curl -sL http://git.io/metalware-installer | /bin/bash
```

### Build from existing directory

Set the `alces_SRC_DIR` variable to point to an existing clone of the repository.  If a clone isn't available in the path you specify the path will be used to house the downloaded code rather than the default `/tmp/metalware.XXXXXX` temporary directory.

```bash
cd /usr/src
git clone https://github.com/alces-software/metalware
export alces_SRC_DIR=/usr/src/metalware
/usr/src/metalware/scripts/bootstrap
```

### Build from an alternative branch

Set the `alces_SOURCE_BRANCH` variable with the name of the branch you wish to build.  Defaults to `master`. e.g.:

```bash
export alces_SOURCE_BRANCH=0.1.0
curl -sL http://git.io/metalware-installer | /bin/bash
```

### Include Tests

Tests are not installed with metalware by default. To include the test modules with the install set `alces_TEST` to any value. Unset `alces_TEST` to revert back to default.

```bash
export alces_TEST=true
curl -sL http://git.io/metalware-installer | /bin/bash
```