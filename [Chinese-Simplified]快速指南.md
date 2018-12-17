> 快速安装、搭建、测试PlatON网络

## 安装PlatON
PlatON支持不同的Linux、Windows、Docker等运行环境，各平台安装指南请参考[PlatON安装指南]([Chinese-Simplified]安装指南)。
现在创建一个目录platon-node，将[PlatON安装指南]([Chinese-Simplified]安装指南)生成的`platon`程序拷贝到在目录platon-node下。

## 连接到网络

### 连接到贝莱世界测试网络
贝莱世界测试网络将在2018年12月底上线，敬请期待。

### 搭建私有网络
如果限制于网络条件不能连接到外部网络，或者希望在本地测试验证PlatON，可[搭建私有网络]([Chinese-Simplified]私有网络)。

### 连接到节点

可通过以下`http`方式 进入`platon`控制台
```
$ ./platon attach http://localhost:6789
```

或者通过以下 `ipc方式` 进入控制台
```
$ ./platon attach ipc:./data/platon.ipc
```

## 创建PlatON账户
为了后面测试方便，我们可以利用`platon`程序方便的创建一个账户。当然通常我们建议用户使用`platon`控制台交互来创建。进入platon-node目录，开始生成一个钱包账户。

```
$ pwd
/home/plalton/
$ mkdir platon-node && cd platon-node
$ ./platon --datadir ./data account new
WARN [12-08|18:15:35.628] Sanitizing cache to Go's GC limits       provided=1024 updated=660
INFO [12-08|18:15:35.630] Maximum peer count                       ETH=50 LES=0 total=50
Your new account is locked with a password. Please give a password. Do not forget this password.
Passphrase:
Repeat passphrase:
Address: {566c274db7ac6d38da2b075b4ae41f4a5c481d21}
```

## 发送交易
```
> eth.sendTransaction({from:"0x566c274db7ac6d38da2b075b4ae41f4a5c481d21",to:"0x3dea985c48e82ce4023263dbb380fc5ce9de95fd",value:10,gas:88888,gasPrice:3333})
"0xa8a79933511158c2513ae3378ba780bf9bda9a12e455a7c55045469a6b856c1b"
```

## 查看账户列表和余额
### 查看账户列表
```
> eth.getAccounts()
["0x566c274db7ac6d38da2b075b4ae41f4a5c481d21", "0x3dea985c48e82ce4023263dbb380fc5ce9de95fd"]
```

### 查看账户余额
```
> eth.getBalance("0x566c274db7ac6d38da2b075b4ae41f4a5c481d21")
998999999999999999990
```