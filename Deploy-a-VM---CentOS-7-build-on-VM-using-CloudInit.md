# Deploy a VM - CentOS 7 build on VM using CloudInit

_Remember to replace configuration arguments enclosed in angular brackets (< >) in this guide with the settings specific to your environment_
 
_e.g. if the IP address for your VM host is 10.10.0.2, then for the instruction:_

    ssh root@<your VM host's IP address> 

Change this to:

    ssh root@10.10.0.2

## Log in to your VM host

    ssh <username>@<your VM host's IP address>

## Set Shell Variables

Run the following commands. These contain information that will be used by subsequent commands. 

Copy each line and paste it in to your terminal/console.

The name of the virtual machine you will create:

    VM_NAME="login1" 

The Fully Qualified Domain Name of the virtual machine you will create:

    VM_FQDN="login1.cluster.local" 

Your username for logging in to your virtual machine:

    ACCOUNT_USERNAME="<your username>" 

Root password for your virtual machine:

    VM_ROOT_PASSWORD="<root password to use in your VM>" 

Capacity of the virtual disk image for your virtual machine:

    VM_DISK_SIZE="50" 

Your SSH *public* key

Note: when viewing your public key, it may be prepended with a string such as 'ssh-rsa', include this in the public key you copy. 

    SSH_PUBLIC_KEY="<public key you wish to use for authentication>"

## Obtain the Virtual Machine Disk Image File

    wget 'https://cloud.centos.org/centos/7/images/CentOS-7-x86_64-GenericCloud.qcow2' -O  /opt/vm/$VM_NAME.qcow2

## Create Cloud-Init Datasource files

The Cloud-Init datasource files contain configuration data. When your VM is powered on, the cloud-init service runs and uses these files to make operating system configuration changes. 

### Create meta-data file 

    cat << EOF > /tmp/meta-data
    instance-id: iid-local01
    dsmode: local
    public-keys:
        - $SSH_PUBLIC_KEY
    EOF

### Create user-data file

    cat << EOF > /tmp/user-data
    #cloud-config
    fqdn: $VM_FQDN
    preserve_hostname: false
    system_info:
      default_user:
        name: $ACCOUNT_USERNAME
        lock_passwd: true
        groups: [wheel, adm, systemd-journal]
        sudo: ["ALL=(ALL) NOPASSWD:ALL"]
        shell: /bin/bash
    bootcmd:
     - echo 'root:$VM_ROOT_PASSWORD' | chpasswd
    runcmd:
     - ifconfig -a  > /dev/console
    EOF

### Create ISO image file

The configuration data defined above will be presented to the VM when it boots, as an ISO image.

    genisoimage -o /opt/vm/$VM_NAME-config.iso -V cidata -r -J /tmp/meta-data /tmp/user-data

## Create and Launch Virtual Machine

Run the following command to create and launch the virtual machine. 
    
    virt-install -n $VM_NAME -r 2048 \
        --os-type=linux \
        --os-variant=rhel7 \
        --disk /opt/vm/$VM_NAME.qcow2,device=disk,bus=virtio,size=$VM_DISK_SIZE \
        --disk path=/opt/vm/$VM_NAME-config.iso,device=cdrom \
        -w network=default,model=virtio \
        --vnc \
        --noautoconsole \
        --import

Take note of the IP address assigned to your virtual machine. This should have appeared on your display. If you are unable to see this, you can find the IP address as follows:

    virsh net-dhcp-leases default

You will see a table, which includes an IP address column and a hostname column. The IP address you need will be the IP address that is in the same row as the hostname, that matches that which you have used for your Virtual Machine. (This was defined earlier in the meta-data file: **/tmp/meta-data** using the **local-hostname** setting).

## Login to your Virtual Machine

Run either the following command to view the output of your virtual machine:

    virsh console $VM_NAME

or connect over SSH

    ssh <username>@<IP address of your VM>

## Post Installation

Cloud-Init does not need to run again and should now be disabled.

    touch /etc/cloud/cloud-init.disabled

Set the hostname permanently, so that it is no longer dependent on Cloud-Init:

    hostnamectl set-hostname `hostname -f`