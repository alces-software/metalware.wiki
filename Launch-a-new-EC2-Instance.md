## Launch a new EC2 Instance

This will be used to host the new cluster. 

1. Log in to your Amazon EC2 Management Console.
2. Select **Launch Instance**

You are now in: Step 1: Choose AMI

3. In the menu that appears on the left, select **AWS Marketplace**.
4. In the search field, type 'CentOS 7', then press enter.
5. _CentOS 7 (x86_64) - with Updates HVM_ appears. Click **Select**.
6. A new window appears titled _CentOS 7 (x86_64) - with Updates HVM_, this displays the cost. The instance type to be created will be _M4 Quadruple Extra Large_. Click **Continue**

You are now in: Step 2: Choose an Instance Type

7. Scroll down the page until you see m4.4xlarge. Click the check box that appears for this row, so it turns blue.
8. Click **Next: Configure Instance Details**

You are now in: Step 3: Configure Instance Details

9. Change the following settings:

Auto-assign Public IP - Choose **Enable** 

Click **Next:Add Storage**

You are now in: Step 4: Add Storage

10. One volume is already presented. Change the size of the volume to 32GiB.

Below **Size (GiB)**, type in 32 and then click **Next: Add Tags**

You are now in: Step 5: Add Tags

Define a tag for your instance.

e.g. I will be using as a key: rossmetal and value: vmhost

In the key field, type: rossmetal
In the value field, type: vmhost

Click **Next, Configure Security Group**

You are now in: Step 6: Configure Security Group

11. Apply any necessary security rules then click **Review and Launch**

You are now in: Step 7: Review Instance Launch

12. Review the details of your instance and then click **Launch**

You will be prompted to provide a key pair to provide access to your instance. Use an existing one or create a new one otherwise.

Finally, you must click the check box shown to acknowledge that you have access to these keys. Then click **Launch Instances**

Your launch of your new instance will commence and updates until it's availability will appear in your browser.