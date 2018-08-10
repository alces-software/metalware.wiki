# Deploy Compute Nodes

Consider the network that our login1 machine is operating on. That, which was specified in the **metal configure domain** step. We will now, build Compute Nodes that will appear on this network.

The **metal hunter** utility, will _hunt_ for machines that appear on the network specified earlier, (which they will, once we have defined and launched them).

Run the command:

    metal hunter

You will see the following output:

_Note that the [  298.603336] shown will not necessarily match the one on your display, but you will notice a decimal number enclosed in square brackets._

    [  298.603336] device eth0 entered promiscuous mode
    Waiting for new nodes to appear on the network, please network boot them now...
    (Ctrl-C to terminate)

As indicated, boot the nodes. But before we boot the nodes, we must first define them.

## Defining Compute Nodes




