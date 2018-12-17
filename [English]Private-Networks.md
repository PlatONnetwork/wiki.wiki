
Sometimes you might not need to connect to the live public network, you can instead choose to create your own private testnet. This is very useful if you don't need to test external contracts and want just to test the technology, because you won't have to compete with other minters and will easily generate a lot of test energon play around.

We assume you are able to install `platon` following the [Installation Instructions](installation-instructions).

Under Ubuntu the node files are saved in the `~/platon-node` directory. Under Windows, the node files are saved in the `D:\platon-node` directory.

## Single node environment

1. Download the public and private key pair generation tool `ethkey` for the corresponding platform [here](http://192.168.9.66/PlatON/platon-go/tags).

2. Run the public and private key pair generation tool `ethkey` to generate a node ID.

- Windows command line:
```
C:\Users\xxx>./ethkey genkeypair
Address : 0xA9051ACCa5d9a7592056D07659f3F607923173ad
PrivateKey: 1abd1200759d4693f4510fbcf7d5caad743b11b5886dc229da6c0747061fca36
PublicKey : 8917c748513c23db46d23f531cc083d2f6001b4cc2396eb8412d73a3e4450ffc5f5235757abf9873de469498d8cf45f5bb42c215da79d59940e17fcb22dfc127
```

- Ubuntu command line:
```
$ chmod u+x ethkey
$ ./ethkey genkeypair
Address : 0xA9051ACCa5d9a7592056D07659f3F607923173ad
PrivateKey: 1abd1200759d4693f4510fbcf7d5caad743b11b5886dc229da6c0747061fca36
PublicKey : 8917c748513c23db46d23f531cc083d2f6001b4cc2396eb8412d73a3e4450ffc5f5235757abf9873de469498d8cf45f5bb42c215da79d59940e17fcb22dfc127
```
PublicKey is the ***node ID***, and PrivateKey its corresponding ***node private key***.

3. Generate a node coinbase account to launch a node and pre-fund the account:
- Windows command line:
```
D:\platon-node> platon.exe --datadir .\data account new
```

- Ubuntu command line:
```
$ pwd
/home/platon/platon-node
$ ./platon --datadir ./data account new
```
Be sure to note the generated **account**.

4. Copy the following genesis file and save it to a file called `platon.json` in the platon-node directory. Change `your-node-pubkey` into the previously generated node ID to make the local common nodes participate in the consensus. Change `your-account-address` into the account generated in step 3.
```
{
    "config": {
    "chainId": 300,
    "homesteadBlock": 1,
    "eip150Block": 2,
    "eip150Hash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "eip155Block": 3,
    "eip158Block": 3,
    "byzantiumBlock": 4,
    "cbft": {
      "initialNodes": ["enode://your-node-pubkey@127.0.0.1:16789"]
    }
  },
  "nonce": "0x0",
  "timestamp": "0x5c074288",
  "extraData": "0x00",
  "gasLimit": "0x47b760",
  "difficulty": "0x40000",
  "mixHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "coinbase": "0x0000000000000000000000000000000000000000",
  "alloc": {
    "your-account-address": {
      "balance": "999000000000000000000"
    }
  },
  "number": "0x0",
  "gasUsed": "0x0",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000"
}
```

5. Configure the private key file of the node:

- Windows command line:
```
D:\platon-node> mkdir .\data\platon
D:\platon-node> echo "1abd1200759d4693f4510fbcf7d5caad743b11b5886dc229da6c0747061fca36" > .\data\platon\nodekey
D:\platon-node> type .\data\platon\nodekey
```

- Ubuntu command line:
```
$ pwd
/home/platon/platon-node
$ mkdir -p ./data/platon
$ echo "1abd1200759d4693f4510fbcf7d5caad743b11b5886dc229da6c0747061fca36" > ./data/platon/nodekey
$ cat ./data/platon/nodekey
```

6. Use the genesis file to execute the following command to initialize the genesis node:

- Windows command line:
```
D:\platon-node> platon.exe --datadir .\data init platon.json
```

- Ubuntu command line:
```
$ ./platon --datadir ./data init platon.json
```
The following prompt indicates that a genesis node was successfully created:
```
Successfully wrote genesis state
```

7. Start nodes

- Windows command line:
```
D:\platon-node> platon.exe --identity "platon" --datadir .\data --port 16789 --rpcaddr 0.0.0.0 --rpcport 6789 --rpcapi "db,eth,net,web3,admin, Personal" --rpc --nodiscover --nodekey ".\data\platon\nodekey"
```

- Ubuntu command line:
```
$ ./platon --identity "platon" --datadir ./data --port 16789 --rpcaddr 0.0.0.0 --rpcport 6789 --rpcapi "db,eth,net,web3,admin,personal" --rpc - -nodiscover --nodekey "./data/platon/nodekey"
```

***Prompt:***

| Option | Description |
| :------------ | :------------ |
| --identity | Specify network name |
| --datadir | Specify the data directory path |
| --rpcaddr | Specify RPC server address |
| --rpcport | Specify RPC protocol communication port |
| --rpcapi | Specify name of the node's RPC API |
| --rpc | Specify HTTP-RPC communication method |
| --nodiscover | Do not enable node discovery |
| --nodekey | Specify node private key file save path |

At this time, log records containing the words "blockNumber" and "growth" appearing in the standard output **indicate that consensus was reached, the chain started successfully, and that blocks are being successfully created**.

We have now built a Platon private network containing a single node with the network name `platon` and a network `ID` of `300`.
You can perform any operation on it, just like on a single node in a public network.

8. Running in the background

So far we have let the `platon` process run in the foreground, which locks the terminal, and if we quit the terminal the program will exit.
Now start the program with nohup under Ubuntu:
```
$ nohup ./platon --identity "platon" --datadir ./data --port 16789 --rpcaddr 0.0.0.0 --rpcport 6789 --rpcapi "db,eth,net,web3,admin,personal" --rpc --nodiscover --nodekey "./data/platon/nodekey" &
```
This way the process will keep running in the background even if you exit the terminal window.


## PlatON cluster
A `PlatON Cluster` is a network consisting of multiple nodes. At this point we assume that you already know how to build a single Platon node. We will now build a network consisting of two nodes; a network of more nodes will follow a similar workflow.

In order to run multiple `platon` nodes locally, you must ensure that:
- Each node instance has a separate data directory (--datadir)
- Each instance runs on a different port, both `platon` and rpc (--port and --rpcport )
- Each node must know about the other
- The IPC port must be restricted or unique

1. Create two data directories called data0 and data1 and two new coinbase accounts:
```
$ ./platon --datadir ./data0 account new
Your new account is locked with a password. Please give a password. Do not forget this password.
Passphrase:
Repeat passphrase:
Address: {9a568e649c3a9d43b7f565ff2c835a24934ba447}

$ ./platon --datadir ./data1 account new
Your new account is locked with a password. Please give a password. Do not forget this password.
Passphrase:
Repeat passphrase:
Address: {ce3a4aa58432065c4c5fae85106aee4aef77a115}
```

2. Run the public-private key pair generation tool to generate two sets of node IDs, where PublicKey is the node ID and PrivateKey is the node private key.


3. Modify the genesis file platon.json.

Add the node information of the two nodes to the **initialNodes** array. Since we are generating a cluster consisting of two nodes, the array length will be two. `your-node-pubkey` is the node ID and the port is the node network port.
Make the coinbase account of node 0 the pre-fund account of the cluster and set an initial balance:
```
......
  "cbft": {
  "initialNodes": [
    "enode://your-node-pubkey0@127.0.0.1:16789",
    "enode://your-node-pubkey1@127.0.0.1:16790"]
  }
......
  "alloc": {
    "9a568e649c3a9d43b7f565ff2c835a24934ba447": {
      "balance": "999000000000000000000"
    }
  },
......
```

4. Create a file called `nodekey` for each node and save the node's private key to it.

5. Initialize the genesis block file for node 0 and start the node:
```
$ ./platon --datadir ./data0 init platon.json
$ ./platon --identity "platon" --ipcdisable --datadir ./data0 --port 16789 --rpcaddr 0.0.0.0 --rpcport 6789 --rpcapi "db,eth,net,web3,admin,personal" - -rpc --nodekey "./data0/platon/nodekey"
```

6. Start node 1:
```
$ ./platon --datadir ./data1 init platon.json
$ ./platon --identity "platon" --ipcdisable --datadir ./data1 --port 16790 --rpcaddr 0.0.0.0 --rpcport 6790 --rpcapi "db,eth,net,web3,admin,personal" - -rpc --nodekey "./data1/platon/nodekey"
```

7. The cluster is set up successfully when both nodes indicate that consensus was reached and that blocks are being inserted into the chain.