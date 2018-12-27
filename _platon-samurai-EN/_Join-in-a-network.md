
## <a name="join_net"></a>How to join in PlatON TestNet

1.When client starts the first time, it switches to the ‘Network Configuration’ interface. Select [Join the PlatON Testnet], the system will initiate as testnet node, connect to the testnet, and synchronize transaction data of blocks.

![Image text](./_platon-samurai-EN/image/Testnet.png)

2.Then the client switches to the ’Welcome to PlatON Samurai’ interface, click [enter]. Congratulations! You have successfully joint PlatON TestNet!

![Image text](./_platon-samurai-EN/image/Welcome_to_Samurai.png)


## <a name="create_private"></a>How to create and join in PlatON Private-net

### Creating private-net

1.When client starts the first time as above, it shows ‘Network Configuration’ interface. Please select [Create the PlatON Private-net], as shown below.

![Image text](./_platon-samurai-EN/image/private-net.png)

2.Configure the [Genesis Block] (1-10s recommended for block interval), click [Create Genesis Block] when completed, as shown below:

![Image text](./_platon-samurai-EN/image/Genesis_Block.png)

3.Fill in all fields and click [Create wallet] as next step, as shown below:

![Image text](./_platon-samurai-EN/image/Wallet_creation.png)

4.Set up nodes’ address (at least 4 nodes), assume Node1 is your current node, please input [Node1 private key], [Node1 IP], [Node1 port]. Then collect and input other nodes’ public key, port and IP respectively. Then click [Init and start Node] to initialize Genesis Block Data and Nodes, as shown below:

![Image text](./_platon-samurai-EN/image/Set_nodes.png)

5.Result confirmation at the end. Below is a sample of successful building of a PlatON private network. As shown below:

![Image text](./_platon-samurai-EN/image/Private-net_success.png)

### Add Private Network

After successfully building a private network, the static node files can be generated and sent to target users. Those target users can join the PlatON network you created as below. 

1.Start the client, and the client switches to the ‘Network Configuration’ interface, select  [Create the PlatON Private-net], as shown below:

![Image text](./_platon-samurai-EN/image/private-net.png)

2.Select [Add Private Network] tap, click ‘Import static node files’ chose a proper static node files, click [Next], as shown below:

![Image text](./_platon-samurai-EN/image/Static_node.png)

3.Set node’s address, input your node’s info: [Node private key], [Node IP], [Node port], click [Add and Start Node] to finish this operation. The system will initiate the current node, connect the selected private-net, and synchronize the data of blocks.

![Image text](./_platon-samurai-EN/image/Add_net_address.png)

