# Create a Login Instance  
  
A Login Instance will be the what users will log in to when connecting to the cluster.

## Obtaining Virtual Machine Images

Create a directory to store the Virtual Machine images:

    mkdir /opt/vm  

Download the virtual machine image:

    wget 'https://cloud.centos.org/centos/7/images/CentOS-7-x86_64-GenericCloud.qcow2' -O  /opt/vm/login1.qcow2

## Setup Login1 Instance Configuration

Create the Meta-data file, copy and past the following into your Console or Terminal and then press Enter.
  
    cat << EOF > /tmp/meta-data
    instance-id: iid-local01
    dsmode: local
    local-hostname: login1.mycluster.local
    public-keys:
      - <your public key>
    EOF

Create user-data file, copy and past the following into your Console or Terminal and then press Enter.
  
    cat << EOF > /tmp/user-data
    #cloud-config
    system_info:
      default_user:
        name: <your username>
        lock_passwd: true
        groups: [wheel, adm, systemd-journal]
        sudo: ["ALL=(ALL) NOPASSWD:ALL"]
        shell: /bin/bash
    bootcmd:
     - echo 'root:<your password>' | chpasswd
    runcmd:
     - ifconfig -a  > /dev/console
    EOF

The meta-data and user-data must now be made available in an ISO image format:
  
    genisoimage -o /opt/vm/login1-config.iso -V cidata -r -J /tmp/meta-data /tmp/user-data

## Create the Login1 Instance

Now it is time to create the login virtual machine. You will need to make a note of the IP address that is assigned to your login1 VM. 


Run the following command:

    virt-install -n login1 -r 2048 \
        --os-type=linux \
        --os-variant=rhel7 \
        --disk /opt/vm/login1.qcow2,device=disk,bus=virtio \
        --disk path=/opt/vm/login1-config.iso,device=cdrom \
        -w network=default,model=virtio \
        --vnc \
        --noautoconsole \
        --import

Then  run the subsequent command shown further below

    virsh console login1

Having entered the previous command you will notice text output being displayed on your console/terminal. Keep an eye out for a line that resembles the following lines..:

    cloud-init[824]: ci-info: | Device |  Up  |    Address     |      Mask     | Scope |     Hw-Address    |
    cloud-init[824]: ci-info: 
    cloud-init[824]: ci-info: |  lo:   | True |   127.0.0.1    |   255.0.0.0   |   .   |         .         |
    cloud-init[824]: ci-info: |  lo:   | True |       .        |       .       |   d   |         .         |
    cloud-init[824]: ci-info: | eth0:  | True | 192.168.122.41 | 255.255.255.0 |   .   | 52:54:00:e7:c0:28 |
    cloud-init[824]: ci-info: | eth0:  | True |       .        |       .       |   d   | 52:54:00:e7:c0:28 |


Look for the device **eth0** in the device column, and make a note of the IP address that appears in that row, shown beneath the **Address** column. In the case shown above, this is 192.168.122.41.

## Login to Login1 Instance

Login as alces

You can use SSH to login to your login1 instance from your VM host. 

    ssh alces@<IP Address>

Type **yes**, when asked 'Are you sure you want to continue connecting (yes/no)?' and you will now be logged in to your login1 VM. Because of the settings in the user-data file created at the start of this guide, no password prompt will appear.

You can switch to the root user now, by entering the following command:

    sudo su -

Login as root

You can also login to your login1 instance as root from your VM host using virsh:

    virsh console login1

Enter **root** as the username and the password set in the bootcmd: section of the user-data file, given at the start of this guide.

## Install Metalware

Login to your login1 instance as root as described above.

Run the following command to download and install metalware. The following command assumes:

1. The CentOS installation is CentOS 7 (as opposed to CentOS 6).
2. 2018.3.0-rc2 is the Metalwear version to be installed.
  
  
    curl -sL http://git.io/metalware-installer | alces_OS=el7 alces_SOURCE_BRANCH='2018.3.0-rc2' /bin/bash 

Metalware installation is now complete.

## Using Metalware for the First Time

Either:

Log out and then log back in again.

     logout

Or run the following command:

    source /etc/profile.d/alces-metalware.sh

Note that the command:

    metal --help

Is used to display helpful information for the use of Metalware.

## Configuring Metal 

Run the following command to set the metal repository:

    metal repo use https://github.com/alces-software/metalware-repo-base.git

Copy plugins into place:

    mv /var/lib/metalware/repo/plugins/* /var/lib/metalware/plugins/

Configure the Metalware domain

    metal configure domain

You will be prompted for configuration parameters:

External DNS server IP (3/62): Set this to the IP address of the DNS server used by the VMHost. To check this, open a termina/console/shell in your VMhost and type at the prompt:

    nslookup

You will notice that a new prompt appears ( the > "greater than" symbol ). Now type:

    server

In this case:

    [root@master1 [ross-master] ~]# nslookup
    > server
    Default server: 10.101.0.1
    Address: 10.101.0.1#53

Which means the external DNS server IP is to be set to: 10.101.0.1

    
Root user SSH key (6/62): 

Run

    openssl passwd -1 <password>

Where <password> is the plaintext password to be used as a root password at the domain level.