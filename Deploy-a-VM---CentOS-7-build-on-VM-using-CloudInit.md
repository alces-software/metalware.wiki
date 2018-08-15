# Deploy a VM - CentOS 7 build on VM using CloudInit

Login to your VM host, as created from the steps shown in CentOS 7 Build on VMhost.

ssh <username>@<your VM host>

## Obtain Virtual Machine disk Image file

    wget 'https://cloud.centos.org/centos/7/images/CentOS-7-x86_64-GenericCloud.qcow2' -O  /opt/vm/<your VM Name>.qcow2

## Create Cloud-Init DataSource files

The Cloud-Init dataSource files contain configuration data. When your VM is powered on, cloud-init runs and uses these files to make operating system changes. 

### Create meta-data file 

    cat << EOF > /tmp/meta-data
    instance-id: iid-local01
    dsmode: local
    local-hostname: <hostname of your VM>
    public-keys:
        - ssh-rsa
          <sha rsa public key goes here>
    EOF

### Create user-data file

    cat << EOF > /tmp/user-data
    #cloud-config
    system_info:
      default_user:
        name: **<username>**
        lock_passwd: true
        groups: [wheel, adm, systemd-journal]
        sudo: ["ALL=(ALL) NOPASSWD:ALL"]
        shell: /bin/bash
    bootcmd:
     - echo 'root:**<password>**' | chpasswd
    runcmd:
     - ifconfig -a  > /dev/console
    EOF

### Create ISO image file

The configuration files with their data will be presented to the virtualmachine when it boots as an ISO image.

    genisoimage -o /opt/vm/<Your VM name>-config.iso -V cidata -r -J /tmp/meta-data /tmp/user-data

## Create and Launch Virtual Machine

Run the following command to create and launch the virtual machine. 

    virt-install -n *login1* -r 2048 \
        --os-type=linux \
        --os-variant=rhel7 \
        --disk /opt/vm/<Your VM name>.qcow2,device=disk,bus=virtio \
        --disk path=/opt/vm/<Your VM name>-config.iso,device=cdrom \
        -w network=default,model=virtio \
        --vnc \
        --noautoconsole \
        --import

Make a note of the IP address assigned to your virtual machine. It should be 192.168.122.n, where n represents some integer between 2 and 254 (inclusive).

## Access Virtual Machine

   

Run either the following command to view the output of your virtual machine:

    virsh console <Your VM name>

or connect over SSH

    ssh <username>@<IP of your VM>