# PlatON Sophia

[![Documentation chat](https://img.shields.io/badge/gitter-Docs%20chat-4AB495.svg)](#)


<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [元智能合约概述](#%E5%85%83%E6%99%BA%E8%83%BD%E5%90%88%E7%BA%A6%E6%A6%82%E8%BF%B0)
    - [Sophia 简述](#sophia-%E7%AE%80%E8%BF%B0)
    - [PlatON 虚拟机](#platon-%E8%99%9A%E6%8B%9F%E6%9C%BA)
- [安装元智能合约编译器](#%E5%AE%89%E8%A3%85%E5%85%83%E6%99%BA%E8%83%BD%E5%90%88%E7%BA%A6%E7%BC%96%E8%AF%91%E5%99%A8)
    - [安装环境要求](#%E5%AE%89%E8%A3%85%E7%8E%AF%E5%A2%83%E8%A6%81%E6%B1%82)
    - [配置合约编写环境](#%E9%85%8D%E7%BD%AE%E5%90%88%E7%BA%A6%E7%BC%96%E5%86%99%E7%8E%AF%E5%A2%83)
    - [合约发布及测试](#%E5%90%88%E7%BA%A6%E5%8F%91%E5%B8%83%E5%8F%8A%E6%B5%8B%E8%AF%95)
    - [常见问题](#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## 元智能合约概述

### Sophia 简述

`PlatON` 所采用的智能合约体系完全不同于传统智能合约。其致力于服务计算世界，
是面向计算的《元智能合约》。本质上是一个去中心化拓扑结构下的 `Serverless` 架构的分布式服务平台。
元智能合约就是部署于其上的`FaaS11（Functions as a Service）`应用。 
用户只需要提交元智能合约代码到 `PlatON` 平台，就可以对外发布服务，
且只需要为执行代码过程中消耗的资源付费。

Sophia 合约采用`c++`语法进行合约的编写，为了更好与`PlatON`平台的进行整合，同时提供了
的丰富类库 - [PlatON合约内置库](#)。结合二者可以让我们更容易的编写出高性能、功能强大的智能合约。

### PlatON 虚拟机

PlatON 虚拟机 `pWASM` 是元智能合约的运行环境。沙盒化运行，完全隔离，合约逻辑中无法访问网络、文件系统和其他外部的资源。
甚至元智能合约之间的访问也是受限的。

## 安装元智能合约编译器

### 安装环境要求

* `cmake` 用于生成构建文件 [CMake下载](https://cmake.org/download/)
* `mingw` 用于执行构建文件 [Mingw64下载](./pkg/mingw64.7z)
* `git-bash` 如果是在`window`环境，强烈建议安装 `gitbash`，很多执行脚本需要借助此工具完成；[快速下载](./pkg/Git-2.9.3-64-bit.exe)

**CMake安装**

一键式安装，根据提示一直下一步即可。

**mingw安装**

下载后无需执行安装动作，配置`PATH`环境变量即可。

### 配置合约编写环境

* 下载官方合约开发工具包
	- `window` 版本：[点击下载](#)
	- `linux`&nbsp;&nbsp;&nbsp;版本：[点击下载](#)
* 配置编译选项及构建；
* 创建第一个Hello示例；

#### 工具包下载安装

从上述地址下载后会得到一个压缩包，放置于某个目录。然后进行解压缩包。假定获取包名为：`PlatON-Contract.tar.gz` ,
用户可以通过解压工具自行进行解压，解压完成后得到目录：`PlatON-Contract` 。目录结构如下：

```txt
├── CMakeLists.txt
├── CMakeModules
├── boost
├── rapidjson
├── docs
├── external
├── hello
├── libc
├── libc++
├── platonlib
├── README.md
├── script
└── user
```

* `external` 用于存放编译过程中需要的二进制包，主要包含`abi`与`bin`文件的生成工具链；
* `hello` 存放了入门示例合约；
* `user` 能量合约范例，仅供参考；
* `platonlib` PlatON  专供的合约与区块链交互的库；具体参考：[PlatON合约内置库](#)


#### 编译及构建

构建环境使用了 `cmake` 的规范，构建前请确保本机的 `cmake` 环境已准备就绪。假设用户设置的目录为：
`{PlatON-Contract}`

**Linux command line**

```shell
$ cd {PlatON-Contract}
$ mkdir build
$ cd build 
$ cmake .. -DWASM_ROOT={PlatON-Contract}/extrnal -DCLANG_ROOT={PlatON-Contract}/extrnal -DPLATON_ROOT={PlatON-Contract}/extrnal
```

**Windows command line(git-bash)**

```shell
$ cd {PlatON-Contract}
$ mkdir build
$ cd build 
$ cmake .. -G "MinGW Makefiles" -DCMAKE_SH="CMAKE_SH-NOTFOUND" -DWASM_ROOT={PlatON-Contract}/extrnal -DCLANG_ROOT={PlatON-Contract}/extrnal -DPLATON_ROOT={PlatON-Contract}/extrnal
```

> 参数选项：`-DWASM_ROOT` `-DCLANG_ROOT` `-DPLATON_ROOT` 用于指明构建必须工具链所需要的根目录。

> windows 下的脚本执行请进入 `git-bash` 窗口执行；

编译完成后，会在 `build` 目录生成对应的 `CMake` 文件，可用于进行下一步构建：
```text
├──build
	├── CMakeCache.txt
	├── CMakeFiles
	├── cmake_install.cmake
	├── hello
	├── libc
	├── libc++
	├── Makefile
	├── platonlib
	└── user
...
```

##### 编译

在 `build` 目录下执行：

**Linux command line**
```shell
$ make  
```

**windows command line**
```shell
$ mingw32-make.exe
```

编译完成后，目录 `hello` `user` 会生成编译后的文件，主要有：\
```text
build/
	├─hello/
		├── CMakeFiles
		├── cmake_install.cmake
		├── hello.bc
		├── hello.cpp.abi.json
		├── hello.cpp.bc
		├── hello.s
		├── hello.wasm
		├── hello.wast
		└── Makefile
```

```text
build/
	├─user/energon/
		├── CMakeFiles
		├── cmake_install.cmake
		├── Makefile
		├── energon.bc
		├── energon.cpp.abi.json
		├── energon.cpp.bc
		├── energon.s
		├── energon.wasm
		└── energon.wast 
```

* `.bc` 连接标准库后的LLVM字节码文件，含所有依赖库；
* `.json` 合约对应的接口描述文件；
* `.s` 汇编文件；
* `.wasm` 合约编译后的二进制文件，字节码指令集； 
* `.wast` 合约编译后的可被认为读懂的指令文件；
* `.cpp.bc` ；LLVM 字节码文件，仅包含合约代码本身的；

> 提醒；如果在编译中出现如下错误信息，请不要惊慌，正常输出。
```code
Could not auto-detect compilation database for file "/workspace/Platon-contract/hello/hello.cpp"
No compilation database found in /workspace/Platon-contract/hello or any parent directory
json-compilation-database: Error while opening JSON database: No such file or directory 
```

#### Hello World 

下面我们演示如何创建一个自己的`hello world` 合约，主要的功能是完成智能合约的数据上链存储与查询功能，并通过事件把结果返回给调用者。

##### 创建工作目录

使用脚本：`{PlatON-Contract}/script/autoproject.sh` 可以快速构建工程目录，该工程目录会默认在
`user` 目录生成。

**Command line**

```shell
$ cd {PlatON-Contract}
$ ./script/autoproject.sh ./ firstdemo 
```

此时新生成的 `firstdemo` 工程的目录结构为：

```text
├──build/ 
├──user/
	├──firstdemo/
		├── firstdemo.cpp
		└── CMakeLists.txt 
```

* `firstdemo.cpp` 为合约源文件，新的合约逻辑可以基于此文件进行更改；
* `CMakeLists.txt` CMake 的描述文件；

> 默认生成的文件内容为空，后续的合约内容需要自行编写。下面介绍一个简单示例。

##### 示例代码分析

```c++
#include <stdlib.h>
#include <string.h>
#include <string>
#include <platon/platon.hpp>

namespace demo {
    class FirstDemo : public platon::Contract
	{
        public:
            FirstDemo(){}
			
			/// 实现父类: platon::Contract 的虚函数
			/// 该函数在合约首次发布时执行，仅调用一次
            void init() 
			{
                platon::println("init success...");
            }
			
			/// 定义Event.
			PLATON_EVENT(Notify, uint64_t, const char *)

        public:
            void invokeNotify(const char *msg)
			{	
				// 定义状态变量
				platon::setState("NAME_KEY", std::string(msg));
                // 日志输出
				platon::println("into invokeNotify...");
				// 事件返回
                PLATON_EMIT_EVENT(Notify, 0, "Insufficient value for the method.");
            }
			
			const char* getName() const 
			{
				std::string value;
				platon::getState("NAME_KEY", value);
				// 读取合约数据并返回
				return value.c_str();
			}
    };
}

// 此处定义的函数会生成ABI文件供外部调用
PLATON_ABI(demo::FirstDemo, invokeNotify)
PLATON_ABI(demo::FirstDemo, getName)

``` 

##### 合约编译 

合约编译是为了将`.cpp` 源码编译成所需要的`abi`与`wasm`二进制文件（虚拟机指令集）。

打开`git-bash`命令窗口：（以下的示例都指windows环境，liunx环境可以参考上面的介绍）

**Command line**

```shell
$ cd {PlatON-Contract}/build/
$ mingw32-make.exe 
```

执行完成后，在`build/user`目录下会生成测试目录；`firstdemo`，同时也生成了目标文件，例如:

```text
├──build/ 
	├──user/
		├──firstdemo/
			├── firstdemo.s
			├── firstdemo.bc 
			├── firstdemo.wast 
			├── firstdemo.wasm 
			├── firstdemo.cpp.abi.json
			├── firstdemo.cpp.bc 
			└── cmake_install.cmake 
```

> 注意：上述目录中，在进行合约发布需要用到的是 `firstdemo.wast` `firstdemo.cpp.abi.json`。

### 合约发布及测试

#### 测试工具介绍

PlatON 平台提供了合约测试工具`cli` 

* window [点击下载](./pkg/cli.exe)
* linux  [点击下载](./pkg/cli)

**命令**
```
$ cli -cmd <command> [-addr contractAddress] [--func funcInfo] -abi <abi_path> -code <wasm_path> [-config <config_path>]
```

* `command` 待执行的命令；
* `abi_path` ABI文件的路径，示例中为：`firstdemo.cpp.abi.json`；
* `wasm_path` WASM文件路径，示例中为：`firstdemo.wasm`；
* `config_path` 配置文件路径，用于配置节点及账户信息；

提示：如果命令行中未明确指明配置文件路径，则会在当前工作路径读取文件：`config.json`。 

配置文件说明：
```JSON
{
  "url":"http://127.0.0.1:8545",
  "gas": "0x9788888",
  "gasPrice": "0x50de00",
  "from":"0x60ceca9c1290ee56b98d4e160ef0453f7c40d219"
} 
```

- `url` PlatON开放的`JSON-RPC`地址信息； 
- `gas` 本次交易所付出的能量数；
- `gasPrice` 本次交易付出的能量单位值；
- `from` 交易发送者的地址，注意，需要节点保证了该账户已进行了解锁动作；

##### 发布合约

在编译目录`{PlatON-Contract}/build/user/firstdemo` 目录中创建`config.json` 配置文件后进行下列操作。

```shell
$ cd {PlatON-Contract}/build/user/firstdemo 
$ cli -cmd deploy -abi ./firstdemo.cpp.abi.json -code ./firstdemo.wasm --config ./config.json 
```

```
trasaction hash: 0xdb0f9a28fcd447702e8d5961f47144d1ea830979e3c984acc8f72c0dca8bdcfc
contract address: 0x43355c787c50b647c425f594b441d4bd751951c1
```

命令执行后，会返回合约地址，如果下一步需要进行合约调用则需要记录该地址信息；

##### 调用合约（发送交易）

合约发布成功后，接下来进行合约调用，示例合约对外暴露了两个方法:`invokeNotify` `getName`，此处
先发送交易调用`invokeNotify`,然后调用`getName`获取值。操作如下：

**交易**

```shell 
$ cd {PlatON-Contract}/build/user/firstdemo
$ cli -cmd invoke -addr "0x43355c787c50b647c425f594b441d4bd751951c1" --func 'invokeNotify("HelloWorld")' --abi ./firstdemo.cpp.abi.json --config ./config.json
```

**查询**

```shell 
$ cd {PlatON-Contract}/build/user/firstdemo
$ cli -cmd invoke -addr "0x43355c787c50b647c425f594b441d4bd751951c1" --func 'getName()' --abi ./firstdemo.cpp.abi.json --config ./config.json
```

> 实际操作中 `invokeNotify` 传入的参数在 `getName` 中查询出来，表示合约发布、交易、查询过程已全部成功。

### 常见问题

#### 基础问题

##### 合约无法发布问题？

**A**: 请确保配置文件中的能量设置合理，使用的账户已在节点侧解锁。

#### 高级问题


#### 更多问题

如果你有其他问题，或者你的问题在这里找不到答案，请在此联系我们 [gitter](#) 或者提交一个 [issue](#) 。
