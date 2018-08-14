# VMhost Build and Configuration

Build and Configure the VMhost - the system that will host your login and compute node virtual machines.

1. Complete a fresh installation of CentOS 7 on a physical machine. 

_CentOS 7 can be downloaded from: _
    https://www.centos.org/download/

2. Disable the NetworkManager:

    systemctl disable NetworkManager

3. Confirm the system time and date is correct:

    date

4. Disable SELinux:

    vim /etc/sysconfig/selinux

Replace the string SELINUX=enforcing, to:

    SELINUX=disabled

Save and exit

5. Set the system hostname:

    hostnamectl sethostname vmhost.alces.network

6. Update the system:

    yum -y update

7. Reboot your system:

    shutdown -r now

Log in to your VMhost and confirm that it's hostname has been changed. You will either see this as part of the command promp, or you can check explicitally by running:

    hostnamectl 

The output will show "Static hostname: <hostname you set in step 5>"

    