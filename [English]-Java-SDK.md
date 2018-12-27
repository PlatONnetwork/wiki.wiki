-   [Overview](#Overview)
-   [Release notes](#Release notes)
    -   [v0.2.0 Release notes](#v0.2.0-Release notes)
-   [Quick start](#Quick start)
    -   [Installation instruction](#Installation instruction)
    -   [Code initialization](#Code initialization)
-   [Contract ](#Contract )
    -   [Contract Sample Code](#Contract Sample Code)
    -   [Contract Java wrapper building](#Contract Java wrapper building)
    -   [Load Contract ](#Load Contract )
    -   [Deploy Contract ](#Deploy Contract )
    -   [Contract function call](#Contract function call)
    -   [Contract sendRawTransaction function](#Contract sendrawtransaction function)
    -   [Contract event](#Contract event)
-   [web3](#web3)
    -   [web3 eth related (standard JSON RPC )](#web3 eth related-standard json-rpc)
        -   [ethAccounts](#ethaccounts)
        -   [ethBlockNumber](#ethblocknumber)
        -   [ethCall](#ethcall)
        -   [ethCoinbase](#ethcoinbase)
        -   [ethEstimateGas](#ethestimategas)
        -   [ethGasPrice](#ethgasprice)
        -   [ethGetBalance](#ethgetbalance)
        -   [ethGetBlockByHash](#ethgetblockbyhash)
        -   [ethGetBlockByNumber](#ethgetblockbynumber)
        -   [ethGetBlockTransactionCountByHash](#ethgetblocktransactioncountbyhash)
        -   [ethGetBlockTransactionCountByNumber](#ethgetblocktransactioncountbynumber)
        -   [ethGetCode](#ethgetcode)
        -   [ethGetFilterChanges](#ethgetfilterchanges)
        -   [ethGetFilterLogs](#ethgetfilterlogs)
        -   [ethGetLogs](#ethgetlogs)
        -   [ethGetStorageAt](#ethgetstorageat)
        -   [ethGetTransactionByBlockHashAndIndex](#ethgettransactionbyblockhashandindex)
        -   [ethGetTransactionByBlockNumberAndIndex](#ethgettransactionbyblocknumberandindex)
        -   [ethGetTransactionByHash](#ethgettransactionbyhash)
        -   [ethGetTransactionCount](#ethgettransactioncount)
        -   [ethGetTransactionReceipt](#ethgettransactionreceipt)
        -   [ethGetWork](#ethgetwork)
        -   [ethHashrate](#ethhashrate)
        -   [ethMining](#ethmining)
        -   [ethNewBlockFilter](#ethnewblockfilter)
        -   [ethNewFilter](#ethnewfilter)
        -   [ethNewPendingTransactionFilter](#ethnewpendingtransactionfilter)
        -   [ethProtocolVersion](#ethprotocolversion)
        -   [ethSendRawTransaction](#ethsendrawtransaction)
        -   [ethSendTransaction](#ethsendtransaction)
        -   [ethSign](#ethsign)
        -   [ethSyncing](#ethsyncing)
        -   [ethPendingTx](#ethpendingtx)
        -   [netListening](#netlistening)
        -   [netPeerCount](#netpeercount)
        -   [netVersion](#netversion)
        -   [web3ClientVersion](#web3clientversion)
        -   [web3Sha3](#web3sha3)

# Overview
> Java SDK is a Java development kit provided by PlatON for Java developers working on PlatON public chain.

# Release notes

## v0.2.0 Release notes

1. Support PlatON smart contracts

# Quick start

## Installation instruction

### Environment requirement

1. jdk1.8

### maven
1. SDK lib address http://sdk.platon.network/content/groups/public/
2. Build by maven configuration
```
<dependency>
    <groupId>com.platon.client</groupId>
    <artifactId>core</artifactId>
    <version>x.x.x</version>
</dependency>
```
3. Build by gradle
```
compile "com.platon.client:core:x.x.x"
```
### Building contract Java wrapper
1. Download SDK package from url: https://github.com/PlatONnetwork/client-sdk-java/releases
2. Folder structures after uncompress
```
.
+-- _bin
|   +-- client-sdk.bat                 //windows executable
|   +-- client-sdk                     //linux executable
+-- _lib
|   +-- cxxx.jar                       //JAR file
```
3. Execute coresponding ./client-sdk command in bin folder above  

```
              _      _____ _     _
             | |    |____ (_)   (_)
__      _____| |__      / /_     _   ___
\ \ /\ / / _ \ '_ \     \ \ |   | | / _ \
 \ V  V /  __/ |_) |.___/ / | _ | || (_) |
  \_/\_/ \___|_.__/ \____/| |(_)|_| \___/
                         _/ |
                        |__/

Usage: client-sdk version|wallet|solidity|truffle|wasm ...
```

## Code initialization
```
Web3j web3 = Web3j.build(new HttpService("http://localhost:6789"));
```

# Contract

## Contract Sample Code

```
namespace platon {
    class ACC : public token::Token {
    public:
        ACC(){}
        void init(){
            Address user(std::string("0xa0b21d5bcc6af4dda0579174941160b9eecb6916"), true);
            initSupply(user, 199999);
        }

        void create(const char *addr, uint64_t asset){
            Address user(std::string(addr), true);
            Token::create(user, asset);
        }

        uint64_t getAsset(const char *addr) const {
            Address user(std::string(addr), true);
            return Token::getAsset(user);
        }

        void transfer(const char *addr, uint64_t asset) {
            Address user(std::string(addr), true);
            Token::transfer(user, asset);
        }
    };
}

PLATON_ABI(platon::ACC, create)
PLATON_ABI(platon::ACC, getAsset)
PLATON_ABI(platon::ACC, transfer)
//platon autogen begin
extern "C" {
    void create(const char * addr,unsigned long long asset) {
        platon::ACC ACC_platon;
        ACC_platon.create(addr,asset);
    }
    unsigned long long getAsset(const char * addr) {
        platon::ACC ACC_platon;
        return ACC_platon.getAsset(addr);
    }
    void transfer(const char * addr,unsigned long long asset) {
        platon::ACC ACC_platon;
        ACC_platon.transfer(addr,asset);
    }
    void init() {
        platon::ACC ACC_platon;
        ACC_platon.init();
    }
}
//platon autogen end
```

## Build contract Java wrapper
1. How to code wasm contract, ABI(wasm file) and BIN(json file), please refer to [wiki](https://github.com/PlatONnetwork/wiki/wiki)
2. Use contract Java wrapper building toolkit
```
client-sdk wasm generate /path/to/token.wasm /path/to/token.cpp.abi.json -o /path/to/src/main/java -p com.your.organisation.name
```

## Load Contract
```
Web3j web3j = Web3j.build(new HttpService("http://localhost:6789"));
Credentials credentials = WalletUtils.loadCredentials("password", "/path/to/walletfile");
Token contract = Token.load("0x<address>|<ensName>", web3j, credentials, GAS_PRICE, GAS_LIMIT);
```

## Deploy Contract
```
Web3j web3 = Web3j.build(new HttpService("http://localhost:6789"));
Credentials credentials = WalletUtils.loadCredentials("password", "/path/to/walletfile");
Token contract = Token.deploy(web3,credentials,GAS_PRICE, GAS_LIMIT,<param1>, ..., <paramN>).send();
```

## Contract ethCall call
```
Request<?, org.web3j.protocol.core.methods.response.EthCall> req = web3j.ethCall(Transaction.createEthCallTransaction(
               "0xa70e8dd61c5d32be8058bb8eb970870f07233155",
               "0xb60e8dd61c5d32be8058bb8eb970870f07233155",
                       "0x0"),
               DefaultBlockParameter.valueOf("latest"));
org.web3j.protocol.core.methods.response.EthCall res = req.send();
String value = res.getValue();

```

## Contract sendRawTransaction call
```
Web3j web3j = Web3j.build(new HttpService("http://localhost:6789"));

String signedData = "0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb970870f072445675058bb8eb970870f072445675";
Request<?, org.web3j.protocol.core.methods.response.EthSendTransaction> req = web3j.ethSendRawTransaction(signedData);
org.web3j.protocol.core.methods.response.EthSendTransaction res = req.send();
String transactionHash = res.getTransactionHash();

```
## Contract event
Assume Contrace has an event "transfer", then we could monitor this event as below

```
String contractAddress = "0x223424fskljlsldfsf";
Event event = new Event("transfer", Arrays.asList(new TypeReference<Address>() {}));
EthFilter filter = new EthFilter(DefaultBlockParameterName.EARLIEST,
        DefaultBlockParameterName.LATEST, contractAddress);
filter.addSingleTopic(EventEncoder.encode(event));
web3j.ethLogObservable(filter).subscribe(log -> {
    System.out.println(log);
});
```

# web3
## web3 eth related (standard JSON RPC)

### ethAccounts
> Returns a list of addresses owned by client

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ------------ ------------ -------
                            (No Parameters)

**Return value**

`Request<?, EthAccounts>`
accounts data member of EthAccounts object

**Sample Code**
```
Request<?, EthAccounts> req = web3j.ethAccounts();
EthAccounts res = req.send();
List<String> accounts = res.getAccounts();
```

### ethBlockNumber
> Returns the number of most recent block

**Parameters**

Name                  Type         Attributes   Description
----------------------- ------------ ------------ -------
                            (No Parameters)

**Return value**

`Request<?, EthBlockNumber>`
blockNumber data member of EthBlockNumber object

**Sample Code**
```
Request<?, EthBlockNumber> req = web3j.ethBlockNumber();
EthBlockNumber res = req.send();
BigInteger blockNumber = res.getBlockNumber();
```

### ethCall
> Executes a new message call immediately without creating a transaction on the block chain

**Parameters**

Name                  Type         Attributes   Description
----------------------- ------------ ------------ -------
    transaction             Transaction            Mandatory    transaction data
    defaultBlockParameter   DefaultBlockParameter  Mandatory    default block parameters

**Return value**

`Request<?, org.web3j.protocol.core.methods.response.EthCall>`
value data member of EthCall object

**Sample Code**
```
Request<?, org.web3j.protocol.core.methods.response.EthCall> req = web3j.ethCall(Transaction.createEthCallTransaction(
                                               "0xa70e8dd61c5d32be8058bb8eb970870f07233155",
                                               "0xb60e8dd61c5d32be8058bb8eb970870f07233155",
                                                       "0x0"),
                                               DefaultBlockParameter.valueOf("latest"));
org.web3j.protocol.core.methods.response.EthCall res = req.send();
String value = res.getValue();
```

### ethCoinbase
> Returns the client coinbase address

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
                            No Parameters

**Return value**

`Request<?, EthCoinbase>`
address data member of EthCoinbase object

**Sample Code**
```
Request<?, EthCoinbase> req = web3j.ethCoinbase();
EthCoinbase res = req.send();
String address = res.getAddress();
```

### ethEstimateGas
> Generates and returns an estimate of how much gas is necessary to allow the transaction to complete. The transaction will not be added to the blockchain. Note that the estimate may be significantly more than the amount of gas actually used by the transaction, for a variety of reasons including EVM mechanics and node performance

**Parameters**

      Name                  Type                    Attributes   Description
    ----------------------- --------------------- ------ -------
    transaction             Transaction            Mandatory    transaction data

**Return value**

`Request<?, EthEstimateGas>`
amountUsed data member of EthEstimateGas object

**Sample Code**
```
Request<?, EthEstimateGas> req = web3j.ethEstimateGas(Transaction.createEthCallTransaction(
                                                             "0xa70e8dd61c5d32be8058bb8eb970870f07233155",
                                                             "0x52b93c80364dc2dd4444c146d73b9836bbbb2b3f", "0x0"));
EthEstimateGas res = req.send();
BigInteger used = res.getAmountUsed();
```

### ethGasPrice
> Returns the current price per gas in wei

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
                            No Parameters

**Return value**

`Request<?, EthGasPrice>`
gasPrice data member of EthGasPrice object

**Sample Code**
```
Request<?, EthGasPrice> req = web3j.ethGasPrice();
EthGasPrice res = req.send();
BigInteger gasPrice = res.getGasPrice();
```

### ethGetBalance

> Returns the balance of the account of given address

**Parameters**

      Name                 Type                  Attributes    Description
    --------------------- --------------------- ------- -------
    address               String                Mandatory    account address
    defaultBlockParameter DefaultBlockParameter Mandatory    block number type

**Return value**

`Request<?, EthGetBalance>`

EthGetBalance's balance data member

**Sample Code**
```
Request<?, EthGetBalance> req = web3j.ethGetBalance("0x407d73d8a49eeb85d32cf465507dd71d507100c1",DefaultBlockParameterName.LATEST);
EthGetBalance res = req.send();
BigInteger balance = res.getBalance();
```


### ethGetBlockByHash
> Returns information about a block by hash

**Parameters**

      Name                         Type                 Attributes    Description
    ---------------------------- --------------------- ------ -------
    blockHash                    DefaultBlockParameter  Mandatory    Hash of a block
    returnFullTransactionObjects boolean                Mandatory    If true it returns the full transaction objects, if false only the hashes of the transactions

**Return value**

`Request<?, EthBlock>`
block data member of EthBlock object

**Sample Code**
```
Request<?, EthBlock> req = web3j.ethGetBlockByHash("0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331", true);
EthBlock res = req.send();
Block block = res.getBlock();
```
### ethGetBlockByNumber
> Returns information about a block by block number

**Parameters**

      Name                         Type                  Attributes    Description
    ---------------------------- ---------------------- ------ -------
    defaultBlockParameter        DefaultBlockParameter  Mandatory    number of a block
    returnFullTransactionObjects boolean                Mandatory    If true it returns the full transaction objects, if false only the hashes of the transactions

**Return value**

`Request<?, EthBlock>`
block data member of EthBlock object

**Sample Code**
```
Request<?, EthBlock> req = web3j.ethGetBlockByNumber(DefaultBlockParameter.valueOf(Numeric.toBigInt("0x1b4")), true);
EthBlock res = req.send();
Block block = res.getBlock();
```

### ethGetBlockTransactionCountByHash
>Returns the number of transactions in a block from a block matching the given block hash

**Parameters**

      Name                         Type                  Attributes    Description
    ---------------------------- ---------------------- ------ -------
    defaultBlockParameter        DefaultBlockParameter  Mandatory    Hash of a block

**Return value**

`Request<?, EthGetBlockTransactionCountByHash>`
transactionCount data member of EthGetBlockTransactionCountByHash object

**Sample Code**
```
Request<?, EthGetBlockTransactionCountByHash> req = web3j.ethGetBlockTransactionCountByHash("0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238");
EthGetBlockTransactionCountByHash res = req.send();
BigInteger count = res.getTransactionCount();
```

### ethGetBlockTransactionCountByNumber
>Returns the number of transactions in a block matching the given block number

**Parameters**

      Name                         Type                  Attributes    Description
    ---------------------------- ---------------------- ------ -------
    defaultBlockParameter        DefaultBlockParameter  Mandatory    Number of a block

**Return value**

`Request<?, EthGetBlockTransactionCountByNumber>`
transactionCount data member of EthGetBlockTransactionCountByNumber object

**Sample Code**
```
Request<?, EthGetBlockTransactionCountByNumber> req = web3j.ethGetBlockTransactionCountByNumber(DefaultBlockParameter.valueOf(Numeric.toBigInt("0xe8")));
EthGetBlockTransactionCountByNumber res = req.send();
BigInteger count = res.getTransactionCount();
```
### ethGetCode
>Returns code at a given address

**Parameters**

      Name                 Type                  Attributes    Description
    --------------------- --------------------- ------- -------
    address               String                Mandatory    account address
    defaultBlockParameter DefaultBlockParameter Mandatory    块高类型

**Return value**

`Request<?, EthGetCode>`
code data member of EthGetCode object

**Sample Code**
```
Request<?, EthGetCode> req = web3j.ethGetCode("0x295a70b2de5e3953354a6a8344e616ed314d7251", DefaultBlockParameter.valueOf(Numeric.toBigInt("0x2")));
EthGetCode res = req.send();
String code = res.getCode();
```
### ethGetFilterChanges
>Polling method for whisper filters. Returns new messages since the last call of this method.

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
    filterId                BigInteger   Mandatory     过滤器Id

**Return value**

`Request<?, EthLog>`
logs data member of EthLog object

**Sample Code**
```
Request<?, EthLog> req = web3j.ethGetFilterChanges(Numeric.toBigInt("0x16"));
EthLog res = req.send();
List<LogResult> logs = res.getLogs();
```

### ethGetFilterLogs
>Returns an array of all logs matching filter with given id.

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
    filterId                BigInteger   Mandatory     过滤器Id

**Return value**

`Request<?, EthLog>`
logs data member of EthLog object

**Sample Code**
```
Request<?, EthLog> req = web3j.ethGetFilterLogs(Numeric.toBigInt("0x16"));
EthLog res = req.send();
List<LogResult> logs = res.getLogs();
```

### ethGetLogs
>Returns an array of all logs matching a given filter object.

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
    ethFilter             EthFilter     Mandatory     nonce

**Return value**

`Request<?, EthLog>`
logs data member of EthLog object

**Sample Code**
```
Request<?, EthLog> req = web3j.ethGetLogs(new EthFilter().addSingleTopic(
              "0x000000000000000000000000a94f5374fce5edbc8e2a8697c15331677e6ebf0b"));
EthLog res = req.send();
List<LogResult> logs = res.getLogs();
```

### ethGetStorageAt

> Returns the value from a storage position at a given address.

**Parameters**

      Name                 Type                  Attributes    Description
    --------------------- --------------------- ------- -------
    address               String                Mandatory    账户地址
    position              BigInteger            Mandatory    索引位置
    defaultBlockParameter DefaultBlockParameter Mandatory    块高Type

**Return value**

`Request<?, EthGetStorageAt>`
data data member of EthGetStorage object

**Sample Code**
```
Request<?, EthGetStorageAt> req = web3j.ethGetStorageAt("0x295a70b2de5e3953354a6a8344e616ed314d7251", BigInteger.ZERO,
                DefaultBlockParameterName.LATEST);
EthGetStorageAt res = req.send();
String data = res.getData();
```
### ethGetTransactionByBlockHashAndIndex
>Returns information about a transaction by block hash and transaction index position.

**Parameters**

      Name            Type       Attributes    Description
    ---------------- ----------- ------ -------
    blockHash              String      Mandatory    hash of block
    transactionIndex       BigInteger  Mandatory    index of transaction

**Return value**

`Request<?, EthTransaction>`
transaction data member of EthTransaction object

**Sample Code**
```
Request<?, EthTransaction> req = web3j.ethGetTransactionByBlockHashAndIndex(
                                                       "0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331",
                                                       BigInteger.ZERO);
EthTransaction res = req.send();
Optional<Transaction> transaction = res.getTransaction();
```
### ethGetTransactionByBlockNumberAndIndex
>Returns information about a transaction by block number and transaction index position.

**Parameters**

      Name                 Type                   Attributes    Description
    ---------------------- --------------------- ------ -------
    defaultBlockParameter  DefaultBlockParameter Mandatory    block number
    transactionIndex       BigInteger            Mandatory    index of transaction

**Return value**

`Request<?, EthTransaction>`
transaction data member of EthTransaction object

**Sample Code**
```
Request<?, EthTransaction> req = web3j.ethGetTransactionByBlockNumberAndIndex(
                                                       DefaultBlockParameter.valueOf(Numeric.toBigInt("0x29c")), BigInteger.ZERO);
EthTransaction res = req.send();
Optional<Transaction> transaction = res.getTransaction();
```

### ethGetTransactionByHash
>Returns the information about a transaction requested by transaction hash.

**Parameters**

      Name                         Type       Attributes    Description
    ---------------------------- ----------- ------ -------
    transactionHash              String      Mandatory    hash of transaction

**Return value**

`Request<?, EthTransaction>`
transaction data member of EthTransaction object

**Sample Code**
```
Request<?, EthTransaction> req = web3j.ethGetTransactionByHash("0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238");
EthTransaction res = req.send();
Optional<Transaction> transaction = res.getTransaction();
```

### ethGetTransactionCount
>Returns the number of transactions sent from an address.

**Parameters**

      Name                  Type                    Attributes   Description
    ----------------------- --------------------- ------ -------
    address                 String                 Mandatory    address
    defaultBlockParameter   DefaultBlockParameter  Mandatory    integer block number, or value defined in DefaultBlockParameterName

**Return value**

`Request<?, EthGetTransactionCount>`
transactionCount data member of EthTransaction object

**Sample Code**
```
Request<?, EthGetTransactionCount> req = web3j.ethGetTransactionCount("0x407d73d8a49eeb85d32cf465507dd71d507100c1",
                                   DefaultBlockParameterName.LATEST);
EthGetTransactionCount res = req.send();
BigInteger count = res.getTransactionCount();
```

### ethGetTransactionReceipt
>Returns the receipt of a transaction by transaction hash.

**Parameters**

      Name           Type     Attributes    Description
    ---------------- ------- ------ -------
    transactionHash  String  Mandatory    hash of transaction

**Return value**

`Request<?, EthGetTransactionReceipt>`
transaction data member of EthGetTransactionReceipt object

**Sample Code**
```
Request<?, EthGetTransactionReceipt> req = web3j.ethGetTransactionReceipt("0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238");
EthGetTransactionReceipt res = req.send();
Optional<EthGetTransactionReceipt> receipt = res.getTransaction();
```
### ethHashrate
>Returns the number of hashes per second that the node is mining with.

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
                            (No Parameters)

**Return value**

`Request<?, EthHashrate>`
hashrate data member of EthHashrate object

**Sample Code**
```
Request<?, EthHashrate> req = web3j.ethHashrate();
EthHashrate res = req.send();
BigInteger hashRate = res.getHashrate();
```
### ethGetWork
>Returns the hash of the current block, the seedHash, and the boundary condition to be met ("target").

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
                            (No Parameters)

**Return value**

`Request<?, EthGetWork>`
Below data member list of EthGetWork object
 currentBlockHeaderPowHash
 seedHashForDag
 boundaryCondition

**Sample Code**
```
Request<?, EthLog> req = web3j.ethGetWork();
EthLog res = req.send();
List<LogResult> logs = res.getLogs();
```

### ethMining
>Returns true if client is actively mining new blocks.

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
                            (No Parameters)

**Return value**

`Request<?, EthMining>`
isMining data member of EthMining object

**Sample Code**
```
Request<?, EthMining> req = web3j.ethMining();
EthMining res = req.send();
boolean isMining = res.isMining();
```
### ethNewBlockFilter
>Creates a filter in the node, to notify when a new block arrives. To check if the state has changed, call ethGetFilterChanges.

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
                            (No Parameters)

**Return value**

`Request<?, EthFilter>`
filterId data member of EthFilter object

**Sample Code**
```
Request<?, EthFilter> req = web3j.ethNewBlockFilter();
EthFilter res = req.send();
String filterId = res.getFilterId();
```
### ethNewFilter
>Creates a filter object, based on filter options, to notify when the state changes (logs). To check if the state has changed, call ethGetFilterChanges.

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
    ethFilter             EthFilter     Mandatory     target filter

**Return value**

`Request<?, EthFilter>`
filterId data member of EthFilter object

**Sample Code**
```
EthFilter ethFilter = new EthFilter().addSingleTopic("0x12341234");
Request<?, EthFilter> req = web3j.ethNewFilter(ethFilter);
EthFilter res = req.send();
String filterId = res.getFilterId();
```
### ethNewPendingTransactionFilter
>Creates a filter in the node, to notify when new pending transactions arrive. To check if the state has changed, call ethGetFilterChanges.

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
                            (No Parameters)

**Return value**

`Request<?, EthFilter>`
filterId data member of EthFilter object

**Sample Code**
```
Request<?, EthFilter> req = web3j.ethNewPendingTransactionFilter();
EthFilter res = req.send();
String filterId = res.getFilterId();
```

### ethProtocolVersion
>Returns the current ethereum protocol version.

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
                            (No Parameters)

**Return value**

`Request<?, EthProtocolVersion>`
protocolVersion data member of EthProtocolVersion object

**Sample Code**
```
Request<?, EthProtocolVersion> req = web3j.ethProtocolVersion();
EthProtocolVersion res = req.send();
String protocolVersion = res.getProtocolVersion();
```
### ethSendRawTransaction
>Creates new message call transaction or a contract creation for signed transactions.

**Parameters**

      Name                  Type            Attributes   Description
    ----------------------- -------------- ------ -------
    signedTransactionData   String         Mandatory    signed transaction data

**Return value**

`Request<?, org.web3j.protocol.core.methods.response.EthSendTransaction>`
transactionHash data member of EthSendTransaction object

**Sample Code**
```
Request<?, org.web3j.protocol.core.methods.response.EthSendTransaction> req = web3j.ethSendRawTransaction(
                                       "0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb970870f"
                                               + "072445675058bb8eb970870f072445675");
org.web3j.protocol.core.methods.response.EthSendTransaction res = req.send();
String transactionHash = res.getTransactionHash();
```

### ethSendTransaction
>Creates new message call transaction or a contract creation, if the data field contains code.

**Parameters**

      Name                  Type            Attributes   Description
    ----------------------- -------------- ------ -------
    signedTransactionData   String         Mandatory    signed transaction data

**Return value**

`Request<?, org.web3j.protocol.core.methods.response.EthSendTransaction>`
transactionHash data member of EthSendTransaction object

**Sample Code**
```
Request<?, org.web3j.protocol.core.methods.response.EthSendTransaction> req = web3j.ethSendTransaction(new Transaction(
                                    "0xb60e8dd61c5d32be8058bb8eb970870f07233155",
                                    BigInteger.ONE,
                                    Numeric.toBigInt("0x9184e72a000"),
                                    Numeric.toBigInt("0x76c0"),
                                    "0xb60e8dd61c5d32be8058bb8eb970870f07233155",
                                    Numeric.toBigInt("0x9184e72a"),
                                    "0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb"
                                    + "970870f072445675058bb8eb970870f072445675"));
org.web3j.protocol.core.methods.response.EthSendTransaction res = req.send();
String transactionHash = res.getTransactionHash();
```
### ethSign
>The sign method calculates an Ethereum specific signature with: sign(keccak256("\x19Ethereum Signed Message:\n" + len(message) + message))).

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
    address                 String      Mandatory    address
    sha3HashOfDataToSign    String      Mandatory    sha3 hash of signed data

**Return value**

`Request<?, EthSign>`
signature data member of EthSign object

**Sample Code**
```
Request<?, EthSign> req = web3j.ethSign("0x8a3106a3e50576d4b6794a0e74d3bb5f8c9acaab",
                               "0xc5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470");
EthSign res = req.send();
String signature = res.getSignature();
```

### ethSyncing
>Returns an object with data about the sync status or false.

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
                            (No Parameters)

**Return value**

`Request<?, EthSyncing>`
EthSyncing object contains sync status

**Sample Code**
```
Request<?, EthSyncing> req = web3j.ethSyncing();
EthSyncing res = req.send();
```

### ethPendingTx
>Returns the pending transaction list.

**Parameters**

      Name                  Type            Attributes   Description
    ----------------------- -------------- ------ -------
                         (No Parameters)

**Return value**

`Request<?, EthPendingTransactions>`
transactions data member of EthPendingTransactions object

**Sample Code**
```
Request<?, EthPendingTransactions> req = web3j.ethPendingTx();
EthPendingTransactions res = req.send();
List<Transaction> transactions = res.getTransactions();
```

### netListening
>Returns true if client is actively listening for network connections.

**Parameters**

      Name                  Type            Attributes   Description
    ----------------------- -------------- ------ -------
                         (No Parameters)

**Return value**

`Request<?, NetListening>`
true or false of listening status from NetListening object

**Sample Code**
```
Request<?, NetListening> req = web3j.netListening();
NetListening res = req.send();
boolean isListening = res.isListening();
```
### netPeerCount
>Returns number of peers currently connected to the client.

**Parameters**

      Name                  Type            Attributes   Description
    ----------------------- -------------- ------ -------
                         (No Parameters)

**Return value**

`Request<?, NetPeerCount>`
quantity data member of NetPeerCount object, representing number of nodes

**Sample Code**
```
Request<?, NetPeerCount> req = web3j.netPeerCount();
NetPeerCount res = req.send();
BigInteger quantity = res.getQuantity();
```

### netVersion
>Returns the current network id.

**Parameters**

      Name                  Type            Attributes   Description
    ----------------------- -------------- ------ -------
                         (No Parameters)

**Return value**

`Request<?, NetVersion>`
netVersion data member of NetVersion object

**Sample Code**
```
Request<?, NetVersion> req = web3j.netVersion();
NetVersion res = req.send();
String version = res.getNetVersion();
```



### web3ClientVersion
>Returns the current client version.

**Parameters**

      Name                  Type            Attributes   Description
    ----------------------- -------------- ------ -------
                         (No Parameters)

**Return value**

`Request<?, Web3ClientVersion>`
web3ClientVersion data member of Web3ClientVersion object

**Sample Code**
```
Request<?, Web3ClientVersion> req = web3j.web3ClientVersion();
Web3ClientVersion res = req.send();
String version = res.getWeb3ClientVersion();
```

### web3Sha3
>Returns Keccak-256 (not the standardized SHA3-256) of the given data.

**Parameters**

      Name                  Type         Attributes   Description
    ----------------------- ----------- ------ -------
      data                  String      Mandatory    the data to convert into a SHA3 hash

**Return value**

`Request<?, Web3Sha3>`
sha3 data member of Web3Sha3 object, which is a hash

**Sample Code**
```
Request<?, Web3Sha3> req = web3j.web3Sha3("0x68656c6c6f20776f726c64");
Web3Sha3 res = req.send();
String sha3 = res.getResult();
```
