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

Now it is time to create the login virtual machine. You will need to make a note of the IP address that is assigned to your login1 VM. 


Run the following command, then immediately run the subsequent command shown further below

    virt-install -n login1 -r 2048 \
        --os-type=linux \
        --os-variant=rhel7 \
        --disk /opt/vm/login1.qcow2,device=disk,bus=virtio \
        --disk path=/opt/vm/login1-config.iso,device=cdrom \
        -w network=default,model=virtio \
        --vnc \
        --noautoconsole \
        --import

    virsh console login1

Having entered the previous command you will notice text output being displayed on your console/terminal. Keep an eye out for text that resembles the following:

[   93.941888] cloud-init[824]: Cloud-init v. 0.7.9 running 'init' at Tue, 07 Aug 2018 10:31:00 +0000. Up 92.40 seconds.
[   95.289734] cloud-init[824]: ci-info: +++++++++++++++++++++++++++++++Net device info++++++++++++++++++++++++++++++++
[   95.295070] cloud-init[824]: ci-info: +--------+------+----------------+---------------+-------+-------------------+
[   95.299521] cloud-init[824]: ci-info: | Device |  Up  |    Address     |      Mask     | Scope |     Hw-Address    |
[   95.316388] cloud-init[824]: ci-info: +--------+------+----------------+---------------+-------+-------------------+
[   95.320788] cloud-init[824]: ci-info: |  lo:   | True |   127.0.0.1    |   255.0.0.0   |   .   |         .         |
[   95.347098] cloud-init[824]: ci-info: |  lo:   | True |       .        |       .       |   d   |         .         |
[   95.351633] cloud-init[824]: ci-info: | eth0:  | True | 192.168.122.41 | 255.255.255.0 |   .   | 52:54:00:e7:c0:28 |
[   95.378387] cloud-init[824]: ci-info: | eth0:  | True |       .        |       .       |   d   | 52:54:00:e7:c0:28 |
[   95.382786] cloud-init[824]: ci-info: +--------+------+----------------+---------------+-------+-------------------+

