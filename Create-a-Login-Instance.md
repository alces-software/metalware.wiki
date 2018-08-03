# Create a Login Instance  
  
A Login Instance will be the instance that users log in to when connecting to the cluster.   
  
## Log in to your vmhost
  
1. Login to your EC2 Control Panel.  
2. Click **EC2** and in the **EC2 Dashboard**, select **Instances**.  
3. Locate your instance, then take a note of its public IP address. Using ssh, connect to the instance as follows:  
4. ssh centos@<your instance's public ip address>  
  
   Note: This assume's your private key is at stored in your home directory as: /home/<your username>/.ssh/id_rsa  
  
   If your private key is located elsewhere, use the following command:  
  
   `ssh -i <your private key> centos@34.245.124.171`  
  
   Once connected you should see a prompt:  
  
    `[centos@ip-<your instance's public ip address> ~]$`
  
  
## Install Virtualisation Packages  
  
This will require root privileges:  
  
    sudo su -

Now install the necessary packages:

    yum -y groupinstall "Virtualization Host"
    yum -y groupinstall "Virtualization Tools"
    yum -y install virt-install 

Enable the libvirtd service:

    systemctl enable libvirtd

Now reboot your server:

    init 6  

## Copy your Private Key to your VMhost Instance

This will allow you to access your the machines in your cluster from your vmhost.  

Copy your private key to your vmhost instance:

    scp <your_private_key> centos@<your instance's public ip address>:/tmp

Move your private key into the correect location and make sure it has the correct ownership and permisions set.

    mv /tmp/aws_ireland /root/.ssh/id_rsa 
    chown root:root /root/.ssh/id_rsa 
    chmod 600 /root/.ssh/id_rsa 