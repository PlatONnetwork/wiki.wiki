- [PlatON 隐私合约开发](#platon-%E9%9A%90%E7%A7%81%E5%90%88%E7%BA%A6%E5%BC%80%E5%8F%91)
    - [简介](#%E7%AE%80%E4%BB%8B)
    - [架构](#%E6%9E%B6%E6%9E%84)
    - [组件介绍](#%E7%BB%84%E4%BB%B6%E4%BB%8B%E7%BB%8D)
        - [Privacy App](#privacy-app)
        - [PlatON](#platon)
        - [Privacy Contract](#privacy-contract)
        - [MPC VM](#mpc-vm)
        - [Privacy Data Service](#privacy-data-service)
        - [Data Source](#data-source)
    - [快速开始](#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)
        - [百万富翁问题](#%E7%99%BE%E4%B8%87%E5%AF%8C%E7%BF%81%E9%97%AE%E9%A2%98)
        - [准备工作环境](#%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C%E7%8E%AF%E5%A2%83)
            - [安装PlatON节点](#%E5%AE%89%E8%A3%85platon%E8%8A%82%E7%82%B9)
            - [安装emp-tool](#%e5%ae%89%e8%a3%85emp-tool)
            - [安装plang编译器](#%E5%AE%89%E8%A3%85plang%E7%BC%96%E8%AF%91%E5%99%A8)
            - [安装protobuf](#%E5%AE%89%E8%A3%85protobuf)
        - [隐私合约](#%E9%9A%90%E7%A7%81%E5%90%88%E7%BA%A6)
            - [隐私合约实现](#%E9%9A%90%E7%A7%81%E5%90%88%E7%BA%A6%E5%AE%9E%E7%8E%B0)
            - [隐私合约编译](#%E9%9A%90%E7%A7%81%E5%90%88%E7%BA%A6%E7%BC%96%E8%AF%91)
            - [隐私合约发布](#%E9%9A%90%E7%A7%81%E5%90%88%E7%BA%A6%E5%8F%91%E5%B8%83)
        - [隐私数据服务实现](#%E9%9A%90%E7%A7%81%E6%95%B0%E6%8D%AE%E6%9C%8D%E5%8A%A1%E5%AE%9E%E7%8E%B0)
        - [隐私应用客户端实现](#%E9%9A%90%E7%A7%81%E5%BA%94%E7%94%A8%E5%AE%A2%E6%88%B7%E7%AB%AF%E5%AE%9E%E7%8E%B0)
    - [深入理解隐私合约编程](#%e6%b7%b1%e5%85%a5%e7%90%86%e8%a7%a3%e9%9a%90%e7%a7%81%e5%90%88%e7%ba%a6%e7%bc%96%e7%a8%8b)
-----------------
# PlatON 隐私合约开发
## 简介

[PlatON](%5bChinese-Simplified%5d+%e5%bf%ab%e9%80%9f%e6%8c%87%e5%8d%97) 平台作为下一代`Trustless`安全数据计算架构，为实现隐私计算提供了基础设施，**MPC**（安全多方计算）为隐私计算提供安全执行的协议实现。PlatON公链网络和外部计算网络组合成一个数据为中心的复合网络，为用户提供安全计算服务，实现数据的价值的流动。在 `PlatON`平台上，**MPC计算虚拟机**（`MPC VM`）作为 PlatON 计算架构中关键组件，其使用**隐私合约**进行`MPC`计算，并提供了稳定的运行时服务。

## 架构

<img src="privacy-contract/images/mpc_structure.png" width = "1000" />  

## 组件介绍

参照上图架构，下面分别介绍组件

### Privacy App
隐私应用客户端，需要基于隐私客户端SDK进行开发，提供给外部用户发起隐私计算、查询计算结果等

### PlatON
PlatON区块链客户端节点（如：A和B），提供区块链核心功能及隐私合约虚拟机(**MPC VM**)

### Privacy Contract
**隐私合约** 是PlatON上一种特殊的安全多方计算（MPC）合约，使用`C++`语言进行开发，运行在`PlatON`公链节点的 MPC计算虚拟机（`MPC VM`）里。隐私合约借助PlatON平台安全多方计算（MPC）的能力，实现了对计算方数据的隐私保护，并提供了安全多方计算服务。进一步了解，请参考：[深入理解隐私合约编程](#%e6%b7%b1%e5%85%a5%e7%90%86%e8%a7%a3%e9%9a%90%e7%a7%81%e5%90%88%e7%ba%a6%e7%bc%96%e7%a8%8b)

### MPC VM
MPC计算虚拟机，提供隐私合约运行时环境，并在底层执行MPC计算对象，实现MPC算法，其依托于PlatON节点服务提供的计算任务服务

### Privacy Data Service
隐私数据服务，基于隐私数据SDK，数据提供方需要实现数据输入服务和相关交易服务，该服务与`MPC VM`关联起来，参与MPC计算。进一步了解，请参考：[深入理解隐私合约编程](#%e6%b7%b1%e5%85%a5%e7%90%86%e8%a7%a3%e9%9a%90%e7%a7%81%e5%90%88%e7%ba%a6%e7%bc%96%e7%a8%8b)

### Data Source
数据源，为隐私数据服务提供原始数据流（如数据库，文件，网络流等），是隐私数据的来源


## 快速开始 
现在使用MPC领域的经典案例[百万富翁问题]快速开始...

### [百万富翁问题]

**案例表述**：两个百万富翁`Alice`和`Bob`想知道他们两个谁更富有，但他们都不想让对方知道自己财富的任何信息。
**解决方案**：使用`MPC`计算，两个富翁可以在不知道对方具体财产的情况下，与对方进行比较，并计算出谁最大（最富有）。

基于PlatON[隐私合约]()，可以很方便地使用MPC解决百万富翁问题，现在我们快速开始了...

### 准备工作环境
**以Ubuntu16.04操作系统为例搭建开发环境**

隐私合约工程的构建依赖以下几个组件：
- PlatON节点
  `PlatON`区块链系节点客户端，提供区块链的核心功能，这里需要开启MPC能力

- protobuf
  [protobuf]提供`proto`格式消息打包和解包能力

- plang编译器
  `plang` 是`PlatON`定制的编译器前端，用来隐私合约编译后输出WASM智能合约、JAVA代理程序

- emp-tool库
  使用`emp-tool`提供核心的MPC计算对象，实现MPC计算

#### 安装PlatON节点

`PlatON`节点安装和开启MPC参考：[PlatON MPC计算节点搭建]([Chinese-Simplified]-私有网络#%e4%b8%ba%e8%8a%82%e7%82%b9%e5%90%af%e7%94%a8MPC%e5%8a%9f%e8%83%bd)

#### 安装emp-tool
克隆emp-tool仓库：
```bash
git clone https://github.com/PlatONnetwork/emp-tool.git
```
emp-tool/include目录包含所需头文件：
```bash
include/
├── batcher.h
├── bit.h
├── block.h
├── comparable.h
├── constants.h
├── emp-tool.def
├── float_circuit.h
├── integer.h
├── number.h
└── swappable.h
```

#### 安装plang编译器
隐私合约需要使用plang编译成WASM智能合约，安装参考：[plang编译器安装](https://github.com/PlatONnetwork/private-contract-compiler/)

#### 安装protobuf
克隆protobuf仓库，MPC库要求`protobuffer`使用`v3.5.2`版本，编译、安装如下:
```bash
# 下载v3.5.2代码
git clone https://github.com/protocolbuffers/protobuf.git --recursive
cd protobuf
git checkout v3.5.2
# 编译安装
mkdir -p build
cd build && cmake ..
sudo make && make install
```

### 隐私合约

隐私合约使用C++语言，编写一个YaoMillionairesProblem函数，带两个参数，第一个参数代表Alice参与方，第二个参数代表Bob参与方，使用`emp::Integer`隐私计算对象数据保护和计算保护。

#### 隐私合约实现
百万富翁问题算法实现代码如下：

```c++
#include <iostream>
#include "integer.h"/* 使用emp-tool库头文件 */

/*
 * Yao's millionaires' problem, show who is richer.
 * Return true, if Alice >= Bob.
 */
bool YaoMillionairesProblem(int money1, int money2) {
    std::cout << __FUNCTION__ << " Alice: " << money1 << " Bob: " << money2 << std::endl;
	// 设置Alice金额
    emp::Integer alice_money(money1, emp::ALICE);
	// 设置Bob金额
    emp::Integer bob_money(money2, emp::BOB);
	
	// 执行比较大小，获取比较结果
    int ret = (alice_money - bob_money).reveal();
    std::cout << __FUNCTION__ << " result(=Alice-Bob): " << ret << std::endl;

    return ret >= 0;
} 
```
保存为文件`YaoMillionairesProblem.cpp`



#### 隐私合约编译

编译隐私合约前， 拷贝emp-tool/include，plang到工作目录，查看工作区目录树类似如下：

```bash
.
├── include                                             # 头文件
│   └── integer.h
├── plang                                               # plang编译器
├── config.json                                         # 配置文件
└── YaoMillionairesProblem.cpp                          # 隐私合约
```

* `YaoMillionairesProblem.cpp` 此处拷入上述案例中的代码
* `plang` 工具是可执行程序，用于编译算法
* `config.json` 配置了两个参与方的基本信息，配置如下：

```json
{
	"invitor": "0x60ceca9c1290ee56b98d4e160ef0453f7c40d219",
	"parties": [
		"0x60ceca9c1290ee56b98d4e160ef0453f7c40d219",
		"0x3771c08952f96e70af27324de11bb380ec388ec3"
	],
	"method-price": {
		"YaoMillionairesProblem": 200000
	},
	"profit-rules": {
		"0x60ceca9c1290ee56b98d4e160ef0453f7c40d219": 1,
		"0x3771c08952f96e70af27324de11bb380ec388ec3": 2
	},
	"urls": {
		"0x60ceca9c1290ee56b98d4e160ef0453f7c40d219": "DirectNodeServer:default -h 10.10.8.155 -p 10001",
		"0x3771c08952f96e70af27324de11bb380ec388ec3": "DirectNodeServer:default -h 10.10.8.155 -p 10002"
	}
}
```

配置文件说明：

* `invitor`      指定邀请方的钱包地址，是parties之一
* `parties`      指定计算参与方的钱包地址，目前只能有两方
* `method-price `   指定方法价格，为每个算法进行定价，示例中将算法`YaoMillionairesProblem`定价为 **200000**
* `profit-rules`   指定计算结束后的分配规则，暂时按计算人数等比例分配
* `urls`         指定计算参与方的通信地址。其中，DirectNodeServer固定，只需要修改ip与port即可，（ip和端口的要求）

编译命令：
```shell
$ ./plang ./YaoMillionairesProblem.cpp -config ./config.json -I ./include  
```

终端输出：

	digest:
	 * IR NAME: MPCYaoMillionairesProblem
	 * IR HASH: 410bcb121d3904ad63dd6b94c6424f27
	 * <p>
	 * IR FUNC HASH(MD5)                 IR FUNC NAME
	 * 0588f14217b11e0f77e50d03a88ba866  YaoMillionairesProblem

文件输出如下:
```
├── code
│   └── java
│       ├── MPCYaoMillionairesProblem.java              # 给数据提供方使用
│       ├── MPCYaoMillionairesProblem-README.TXT
│       ├── ProxyYaoMillionairesProblem.java            # 给计算发起方使用
│       └── ProxyYaoMillionairesProblem-README.TXT
├── mpcc.cpp                                            # 生成WASM合约
└── YaoMillionairesProblem.cpp.bc                       # 生成的ir二进制
```

注意：配置文件或隐私合约内容的更新，都需要重新编译。

`plang`编译器详细使用，参考： [plang编译器使用手册](https://github.com/PlatONnetwork/wiki/wiki/_plang%e7%bc%96%e8%af%91%e5%99%a8%e4%bd%bf%e7%94%a8%e6%89%8b%e5%86%8c)

#### 隐私合约发布

上一步编译获得的文件`mpcc.cpp`为`WASM`合约，需要经过进一步编译并发布到区块链上。
具体请参考：[WASM合约使用手册](https://github.com/PlatONnetwork/wiki/wiki/%5BChinese-Simplified%5D-Wasm%E5%90%88%E7%BA%A6%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97)

假定合约发布后的合约地址为：
> 0x43355c787c50b647c425f594b441d4bd75198888

### 隐私数据服务实现

隐私数据服务接入涉及到两个参与计算节点，一个代表Alice, 一个代表Bob。以下步骤将以最简方式演示
如何接入MPC-SDK，并最终打包为可执行的`Jar`程序。

此步需要动手完成部分编码以便对输入的获取方式进行定义，目前只提供java版本的SDK，读者需具备一定的java编程基础。

* 创建普通的Java Maven工程，修改`pom.xml`,添加maven仓库地址

```xml
    <repositories>
        <repository>
            <id>juzixmaven</id>
            <name>juzix maven</name>
            <url>http://sdk.juzix.net/content/groups/public/</url>
        </repository>
    </repositories>
```

* 引入`mpc-data-sdk`依赖

```xml
<dependency>
	<groupId>net.platon.mpc</groupId>
	<artifactId>mpc-data-sdk</artifactId>
	<version>1.0</version>
</dependency>
```

* 编写代码

将`Plang`编译之后生成java代码中`MPCYaoMillionairesProblem.java`放入`net.platon.vm.mpc`包下，
并实现`inputImpl`方法。`不要修改包名！！！`。`ProxyYaoMillionairesProblem.java`在发起计算时需要使用。

Alice方只需要实现`MPCYaoMillionairesProblem_YaoMillionairesProblem_int_int_01`中的方法即可，如下：
```java
/**
 * YaoMillionairesProblem(int,int)
 */
final class MPCYaoMillionairesProblem_YaoMillionairesProblem_int_int_01 extends mpc_f_0588f14217b11e0f77e50d03a88ba866_01 {
    public byte[] inputImpl(final InputRequestPara para) {
        int ret_value = 0;
        // TODO: assemble data

        ret_value = 1000000; // Alice 1 million
		
        return Data.Int32(ret_value);
    }
}
```

Bob方只需要实现`MPCYaoMillionairesProblem_YaoMillionairesProblem_int_int_02`中的方法即可，如下：
```java
/**
 * YaoMillionairesProblem(int,int)
 */
final class MPCYaoMillionairesProblem_YaoMillionairesProblem_int_int_02 extends mpc_f_0588f14217b11e0f77e50d03a88ba866_02 {
    public byte[] inputImpl(final InputRequestPara para) {
        int ret_value = 0;
        // TODO: assemble data

        ret_value = 2000000; // Bob 2 million

        return Data.Int32(ret_value);
    }
}
```

类名格式说明

> 文件名与方法名恰好一样并且都还不短，所以不要纠结类名重复或太长，不要修改方法名！

`MPCYaoMillionairesProblem_YaoMillionairesProblem_int_int_01` 

	- MPCYaoMillionairesProblem        MPC+文件名
	- YaoMillionairesProblem           方法名
	- int_int                          两个输入参数的类型
	- 01                               输入角色,Alice为01,Bob为02

`mpc_f_0588f14217b11e0f77e50d03a88ba866_01`

	- mpc_f                             前缀
	- 0588f14217b11e0f77e50d03a88ba866  方法YaoMillionairesProblem的MD5值,这里使用MD5是为了以后使用函数重载考虑的
	- 01                                输入角色

**注意：数据提供方务必实现代理类中的`InputImpl`方法，否则计算时拿到的数据都是相关类型的默认值。**

* 定义程序入口

新增应用主类用来编写程序入口，该入口主要用于启动应用程序，接受参数并启动服务：
```java
public class Client {
    public static void main(String[] args) {
        ConfigInfo cfgInfo = new ConfigInfo(args);
        // you can set cfgInfo.xxx here to overwrite args from command
        AppClient app = new AppClient(cfgInfo);
        app.start(args);
    }
}
```

说明：启动需要一下3个参数，该参数可以通过args传入，也可以在`main`函数通过硬编码指定。

参数说明：

| 参数       | 说明        | 可空 |
| :---------- | :----------- | :---- |
| walletPath | 钱包路径    | 否   |
| walletPass | 钱包密码    | 否   |
| iceCfgFile | ICE配置文件 | 否   |

* 配置文件准备

Alice方的配置cfg.client1.config如下：
```
TaskCallback.Proxy=tasksession:default -h 192.168.18.31 -p 10001
Callback.Client.Endpoints=default -h 10.10.8.163
```

Bob方的配置cfg.client2.config如下：
```
TaskCallback.Proxy=tasksession:default -h 192.168.18.31 -p 10002
Callback.Client.Endpoints=default -h 10.10.8.163
```

其中`TaskCallback.Proxy`的端口地址为分别启动两个PlatON节点时参数`--mpc.ice`配置中的MPC服务地址和端口，
如果启动节点的时候没有指定`--mpc.ice`的配置，则默认端口是`8201`；
`Callback.Client.Endpoints`为Client所在的服务器地址。

* 打包及运行

可以将该maven项目打成可执行的jar包运行，也可直接执行main函数，我们以jar包的形式运行,命令入下：

Alice方：
```bash
$ java -jar mpc-data-sdk-client1-1.0-SNAPSHOT.jar --walletPath=./config/60ceca9c1290ee56b98d4e160ef0453f7c40d219 --walletPass=11111111 --iceCfgFile=./config/cfg.client1.linux.config
```

Bob方：
```bash
$ java -jar mpc-data-sdk-client2-1.0-SNAPSHOT.jar --walletPath=./config/3771c08952f96e70af27324de11bb380ec388ec3 --walletPass=11111111 --iceCfgFile=./config/cfg.client2.linux.config
```

上述命令会在启动会与MPC计算节点进行连接，需要注意的是Alice必须与Alice计算节点相连，Bob与Bob计算节点
相连，当连接只有当各自的连接都成功，才能进行下一步操作。

连接成功之后在各自节点日志中能看到一下信息：
```
[mpc_task_session_impl.cpp:15:registTransactionCallback] ##  user_address:0x60ceca9c1290ee56b98d4e160ef0453f7c40d219, registTransactionCallback
[mpc_task_session_impl.cpp:26:registerIR]    ## ir_hash:0x60ceca9c1290ee56b98d4e160ef0453f7c40d219, registerIR
```

```
[mpc_task_session_impl.cpp:15:registTransactionCallback]##  user_address:0x3771c08952f96e70af27324de11bb380ec388ec3, registTransactionCallback 
[mpc_task_session_impl.cpp:26:registerIR]	## ir_hash:0x3771c08952f96e70af27324de11bb380ec388ec3, registerIR 
```

**注意：Alice方和Bob方的启动没有先后顺序。**

### 隐私应用客户端实现

在MPC环境搭建完毕，隐私数据服务已经开启后，用户可以构建PlatON隐私应用客户端，来发起计算，查询结果等，下面展示详细步骤：

前置条件：
* 已正常运行两个MPC计算节点；
* 数据提供程序已与各计算节点相连成功；
* 准备好计算参与方的钱包及密码；
* 已获得`WASM`合约在链上的合约地址；

**创建工程**

这里我们使用IDE进行调试

- 新建maven工程，在pom.xml中加入`mpc-proxy-sdk`依赖。
```xml
<dependency>
    <groupId>net.platon.mpc</groupId>
    <artifactId>mpc-proxy-sdk</artifactId>
    <version>1.0</version>
</dependency>
```

- 添加maven仓库地址
```xml
<repositories>
    <repository>
        <id>alimaven</id>
        <name>aliyun maven</name>
        <url>http://sdk.juzix.net/content/groups/public/</url>
    </repository>
</repositories>
```

**编写代码**

将`Plang`编译之后生成java代码中`ProxyYaoMillionairesProblem.java`放入`platon.mpc.proxy`包下，`不要修改包名！！！`，并创建程序入口，main函数实现如下：

```java
public static void main(String[] args) {
    /*
    * 0. 需要提供以下参数
    */
    //计算发起方钱包文件
    String walletPath = "config/60ceca9c1290ee56b98d4e160ef0453f7c40d219";
    //钱包密码
    String walletPass = "11111111";
    //对应节点的RPC端口地址
    String url = "http://1.1.1.1:11111";
    //发布的对应WASM合约地址
    String contractAddress = "0x43355c787c50b647c425f594b441d4bd75198888";

    /*
    * 1. 新建一个客户端
    */
    ProxyYaoMillionairesProblem client = new ProxyYaoMillionairesProblem(url, walletPath, walletPass);
    client.setContractAddress(contractAddress);

    /*
    * 2. 发起计算，并获取计算交易hash,如果失败会重试3次
    */
    String transactionHash = client.startCalc(ProxyYaoMillionairesProblem.Method.boolean_YaoMillionairesProblem_int_int, 3);

}
```

**发起计算**

启动main函数，就可以发起计算了，此时在控制台中会输出发起计算的交易hash:
```
transaction hash: 0xa7423e579c6a6bbbc57d6201c6bef3f09944bad78c7036f0108fa27daef5ff6c
```

计算过程需要出20个块后才有日志输出和结果，计算成功后，在两方节点日志中会分别出现以下信息：
```
===================================================
        taskId: 54396487fef9eb7e3a098755ed88e187866e6d2032aba55592a1ba2e0ab7b4e8
        pubkey: a363d1243646b6eabf1d4851f646b523f5707d053caab95022f1682605aca0537ee0c5c14b4dfa76dcbce264b7e68d59de79a42b7cda059e9d358336a9ab8d80
        irhash: e12d98408141b5fc94d84830465db225
        method: YaoMillionairesProblem
        extras: 
        txaddr: 0x60Ceca9c1290EE56b98d4E160EF0453F7C40d219
        iraddr: 0x43355C787c50b647C425f594b441D4BD751951C1
       invitor: yes
          role: ALICE
        irpath: data/ir//e12d98408141b5fc94d84830465db225.data
   method_hash: 0588f14217b11e0f77e50d03a88ba866
     transhash: 
        status: PROCESS_OK
        errmsg: OK
===================================================
```
```
===================================================
         taskId: 54396487fef9eb7e3a098755ed88e187866e6d2032aba55592a1ba2e0ab7b4e8    
         pubkey: a363d1243646b6eabf1d4851f646b523f5707d053caab95022f1682605aca0537ee0c5c14b4dfa76dcbce264b7e68d59de79a42b7cda059e9d358336a9ab8d80
         irhash: e12d98408141b5fc94d84830465db225
         method: YaoMillionairesProblem
         extras: 
         txaddr: 0x60Ceca9c1290EE56b98d4E160EF0453F7C40d219  
         iraddr: 0x43355C787c50b647C425f594b441D4BD751951C1  
        invitor: no
           role: BOB
         irpath: data/ir//e12d98408141b5fc94d84830465db225.data
    method_hash: 0588f14217b11e0f77e50d03a88ba866
      transhash: 0x675cf6dfaea7901f5116b1b6458af3a351b0b41962ebb27544f7dbe2d6a7fd80
         status: PROCESS_OK
         errmsg: OK
 ===================================================

```
***注意***：只有在两方均出现`PROCESS_OK`才算计算成功。

**查询结果**

可通过sdk中提供的方法获取，实现如下：
```java
public static void main(String[] args) {
    /*
    * 0. 需要提供以下参数
    */
    //计算发起方钱包文件
    String walletPath = "config/60ceca9c1290ee56b98d4e160ef0453f7c40d219";
    //钱包密码
    String walletPass = "11111111";
    //对应节点的RPC端口地址
    String url = "http://1.1.1.1:11111";
    //发布的对应WASM合约地址
    String contractAddress = "0x43355c787c50b647c425f594b441d4bd75198888";

    /*
    *  新建一个客户端
    */
    ProxyYaoMillionairesProblem client = new ProxyYaoMillionairesProblem(url, walletPath, walletPass);
    client.setContractAddress(contractAddress);

   /*
    * 通过发起计算交易hash,查询结果，超时1s
   */
   String cipher = client.getResultByTransactionHash(transactionHash, 1000);
        if (cipher != null) {
            boolean b = client.getBool(cipher);
            logger.info("Client1 result : {} richer", b ? "alice" : "bob");
        } else {
            logger.info("try later!");
        }
   }
}
```

***注意***：通过交易hash返回的结果cipher是密文，在getBool(cipher)中会将密文解密，然后转换为相应类型。注意只能由上一步中的计算发起方解密，获取明文，其他方只能获取密文，如果是密文，则会转换失败。

查询交易回执如下：
```
{
  blockHash: "0x7b59c274d6e4e67cbee9e92e754ada44e6ff88fe4de632680758a3d6eb9eecc0",
  blockNumber: 4977,
  contractAddress: null,
  cumulativeGasUsed: 112767,
  from: "0x60ceca9c1290ee56b98d4e160ef0453f7c40d219",
  gasUsed: 112767,
  logs: [{
      address: "0xb136a7190dd23c57c1d8f07011174af3bbe3cfe2",
      blockHash: "0x7b59c274d6e4e67cbee9e92e754ada44e6ff88fe4de632680758a3d6eb9eecc0",
      blockNumber: 4977,
      data: "0xf84301b84064396361306232363866376163336339323732313565666234636335653038393339336631376631663336363765656666313664396536653836313866353137",
      logIndex: 0,
      removed: false,
      topics: ["0x9938524d0b7638d8cb06ef86cc46ae3074007aea703ce237efe1470b6bdb5f31"],
      transactionHash: "0xa7423e579c6a6bbbc57d6201c6bef3f09944bad78c7036f0108fa27daef5ff6c",
      transactionIndex: 0
  }],
  logsBloom: "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000020000000000000000000000010000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000100000000000000000000000004000000000000000000000000000000000000000000000000000000000000000000000800000000000000000000000000000000",
  status: "0x1",
  to: "0xb136a7190dd23c57c1d8f07011174af3bbe3cfe2",
  transactionHash: "0xa7423e579c6a6bbbc57d6201c6bef3f09944bad78c7036f0108fa27daef5ff6c",
  transactionIndex: 0
}
```
***注意***：在获取的结果回执中，如果logs中为空，则说明任务执行失败！

更多细节与描述参考完整工程[mpc-proxy-sdk](https://github.com/PlatONnetwork/privacy-contract-sdk/blob/master/README.md)。

## 深入理解隐私合约编程
了解更多隐私合约开发细节，请参考：[隐私合约编程指南](privacy-contract/_MPC-Dev-Guide)

-----------------------
[百万富翁问题]:https://en.wikipedia.org/wiki/Yao%27s_Millionaires%27_Problem
[protobuf]:https://github.com/protocolbuffers/protobuf