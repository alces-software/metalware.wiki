# Deploy a VM - CentOS 7 build using CentOS 7 Installer
  
Login to your VM host, as created from the steps shown in [CentOS 7 Build on VMhost](https://github.com/alces-software/metalware/wiki/CentOS-7-Build-on-VMhost).

    ssh <username>@<your VM host>

# Set Shell Variables

Run the following commands. These provide information that will be used by subsequent commands. 

    VM_NAME="login1"
    DISK_SIZE="50"

## Obtain CentOS 7 image for your VM.

In the steps shown here, an CentOS ISO image is download from the centos.org official website on to the VM host.

Create a directory to store the CentOS ISO image:

    mkdir /opt/vm/isos

Download the CentOS 7 "Minimal ISO" Image:

    wget http://isoredirect.centos.org/centos/7/isos/x86_64/CentOS-7-x86_64-Minimal-1804.iso

## Create VM

Run the following command to Create your VM:

_Replace the arguments to the options shown in angle brackets <> by what is suitable for your system_

_Note:
   size=<Size in GBs> is the size in GBs of the virtual machine image that will be created. Ensure the size option is set to a value that will allow enough room for you to deploy at least four other nodes._

    virt-install --name $VM_NAME \
                 --ram=2048 \
                 --vcpus=1 \
                 --file /opt/vm/$VM_NAME.qcow2,size=$DISK_SIZE \
                 --os-type=linux \ 
                 --extra-args="console=tty0" \
                 -v --graphics=none \
                 --console pty,target_type=serial \
                 --extra-args "console=ttyS0,115200n8 serial" \
                 --location /opt/vm/isos/CentOS-7-x86_64-Minimal-1804.iso 

Now the Virtual Machine will power on and CentOS installer will run. This will be in text based mode. Follow the onscreen instructions until the installation is complete. In particular, ensure the following is set correctly:

    * Network Configuration:
        * Enable the network adapter that has been detected, "ensN" ( N is an integer).
        * Set the hostname
    * Installation source: local media
    * Time settings: timezone
    * Software selection: minimal install






