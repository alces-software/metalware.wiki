# Create a Login Instance

1. Login to your EC2 Control Panel.
2. Click **EC2** and in the **EC2 Dashboard**, select **Instances**.
3. Locate your instance, then take a note of its public IP address. Using ssh, connect to the instance as follows:
4. ssh centos@<your instance's public ip address>

   Note: This assume's your private key is at stored in your home directory as: /home/<your username>/.ssh/id_rsa

   If your private key is located elsewhere, use the following command:

   ssh -i <your private key> centos@34.245.124.171

   Once connected you should see a prompt:

   [centos@ip-<your ip address> ~]$
