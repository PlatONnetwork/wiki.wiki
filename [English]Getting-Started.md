
> Quickstart: Installing and running PlatON nodes

## Installing PlatON
PlatON supports various Linux flavors as well as Windows and Docker. For each platform installation instructions, please refer to [PlatON Installation Instructions]([English]installation-instructions).

## Creating PlatON accounts
Accounts are easily created using the `platon` program, although we do recommend using the interactive `platon` console. The commands below will create an account before creating the private network genesis block so the account can receive a `pre-fund`. First create a directory called "platon-node" to store node information, then enter the directory and generate your first wallet account.
```
$ pwd
/home/platon/
$ mkdir platon-node && cd platon-node
$ ./platon --datadir ./data account new
WARN [12-08|18:15:35.628] Sanitizing cache to Go's GC limits provided=1024 updated=660
INFO [12-08|18:15:35.630] Maximum peer count ETH=50 LES=0 total=50
Your new account is locked with a password. Please give a password. Do not forget this password.
Passphrase:
Repeat passphrase:
Address: {566c274db7ac6d38da2b075b4ae41f4a5c481d21}
```

## Connecting to the network

### Connect to the Baleyworld testnet
The Baleyworld testnet will be available at the end of December 2018, so stay tuned.

### Building a private network
If you are unable to connect to external networks, or if you want to test Platon locally, see [Creating private networks](create-private-network).

### Connecting to nodes

The `platon` console can be accessed over HTTP:
```
$ ./platon attach http://localhost:6789
```

Or using IPC:
```
$ ./platon attach ipc:./data/platon.ipc
```

## Sending transactions
```
> eth.sendTransaction({from:"0x566c274db7ac6d38da2b075b4ae41f4a5c481d21",to:"0x3dea985c48e82ce4023263dbb380fc5ce9de95fd",value:10,gas:88888,gasPrice:3333})
"0xa8a79933511158c2513ae3378ba780bf9bda9a12e455a7c55045469a6b856c1b"
```

## Viewing account list and balance
### Viewing account list
```
> eth.getAccounts()
["0x566c274db7ac6d38da2b075b4ae41f4a5c481d21", "0x3dea985c48e82ce4023263dbb380fc5ce9de95fd"]
```

### Viewing account balance
```
> eth.getBalance("0x566c274db7ac6d38da2b075b4ae41f4a5c481d21")
998999999999999999990
```