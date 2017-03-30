## Supported platforms

Alces Metalware currently supports the following platforms/distributions:

* Enterprise Linux 6 distributions: RHEL, CentOS, Scientific Linux (`el6`)
* Enterprise Linux 7 distributions: RHEL, CentOS, Scientific Linux (`el7`)

## Prerequisites

The install scripts handle the installation of all required packages from your distribution and will install on a minimal base.  For Enterprise Linux distributions installation of the `@core` and `@base` package groups is sufficient.

## tl;dr Remaining Installation Guide
Running the following command will install the Centos 7 version of metalware
```bash
curl -sL http://git.io/metalware-installer | sudo alces_OS=el7 /bin/bash
```