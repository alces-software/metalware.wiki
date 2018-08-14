# VMhost Build and Configuration

Build and Configure the VMhost - the system that will host your login and compute node virtual machines.

Complete a fresh installation of CentOS 7 on a physical machine. 

_CentOS 7 can be downloaded from: https://www.centos.org/download/_

## Configuring your CentOS 7 Installation

Login to your machine and make the following changes:

Disable the NetworkManager:

    systemctl disable NetworkManager

Confirm the system time and date is correct:

    date

Disable SELinux:

    vim /etc/sysconfig/selinux

Replace the string SELINUX=enforcing, to:

    SELINUX=disabled

Save and exit

Set the system hostname:

    hostnamectl sethostname vmhost.alces.network

Update the system:

    yum -y update

Reboot your system:

    shutdown -r now

Log in to your VMhost and confirm that it's hostname has been changed. You will either see this as part of the command promp, or you can check explicitally by running:

    hostnamectl 

The output will show "Static hostname: <hostname you set in step 5>"

    