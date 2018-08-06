# Create a Login Instance  
  
A Login Instance will be the what users will log in to when connecting to the cluster.

## Obtaining Virtual Machine Images

Create a directory to store the Virtual Machine images:

    mkdir /opt/vm  

Download the virtual machine image:

    wget 'https://cloud.centos.org/centos/7/images/CentOS-7-x86_64-GenericCloud.qcow2' -O  /opt/vm/login1.qcow2

Create the Meta-data file, by entering on the command line:
  
    cat << EOF > /tmp/meta-data
    instance-id: iid-local01
    dsmode: local
    local-hostname: login1.mycluster.local
    public-keys:
      - <your public key>
    EOF

Create user-data file
  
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

Ensure that the string "EOF" is not present in the files

    vi /tmp/user-data
    vi /tmp/meta-data

Remove "EOF" strings. Then save and close.

The meta-data and user-data must now be made available in an ISO image format:
  
    genisoimage -o /opt/vm/login1-config.iso -V cidata -r -J /tmp/meta-data /tmp/user-data

Now it is time to create the login virtual machine. Run the following command:

    virt-install -n login1 -r 2048 \
        --os-type=linux \
        --os-variant=rhel7 \
        --disk /opt/vm/login1.qcow2,device=disk,bus=virtio \
        --disk path=/opt/vm/login1-config.iso,device=cdrom \
        -w network=default,model=virtio \
        --vnc \
        --noautoconsole \
        --import