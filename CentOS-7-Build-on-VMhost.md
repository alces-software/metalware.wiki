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

Log in to your VMhost and confirm that the hostname has been successfully changed. You should see the new hostname you set as part of your command promot,but you can check explicitly by running:

    hostnamectl 

The output will show "Static hostname: <hostname you set in step 5>"

## Install Virtualisation Packages

The following packages are used specifically for administration of virtual machines.

    yum -y groupinstall "Virtualization Platform" "Virtualization Tools"
    yum -y install virt-viewer virt-install

Start the Virtualisation service

    systemctl start libvirtd

Set the Virtualisation service to be started each time your VMhost is booted:

    systemctl enable libvirtd

Create a storage pool that libvirtd - the virtualisation service, will use for your virtual machines.

    virsh pool-define-as local dir - - - - "/opt/ha/vm/"
    virsh pool-build local
    virsh pool-start local
    virsh pool-autostart local

Install Gnome Desktop

    yum -y groupinstall "Gnome Desktop"

Proceed to the next phase:

[Deploying Your First VM](https://github.com/alces-software/metalware/wiki/Deploying-Your-First-VM)