# 隐私合约

## 依赖组件

- Google Protobuf 库

  编译pb文件为对应编/解码头文件和源文件， 提供pb消息打包和解包能力。

- clang 编译器

  clang编译器负责对c++程序编译。隐私合约使用c++编写，需要编译生成IR文件（编译中间文件）或字节码文件提供给`JIT虚拟机`执行。

- plang 编译器

  plang是PlatON定制的编译器前端。它把隐私合约编译后输出算法IR(或字节码）、wasm智能合约、JAVA代理程序。

  plang编译器运行时依赖于clang，它需要与clang安装到同一个目录，一般将plang拷贝到clang所在的目录即可。

- PlatON 隐私计算组件库

  提供隐私计算相关的头文件等，已经内置到编译器中。


## 隐私计算基础类型

隐私合约支持8位、16位、32位、64位整型以及其他任意长度的整型计算，统一使用隐私计算运算类型**platon::mpc::Integer**来表示隐私数据，借助MPC计算协议进行多方安全计算。
计算双方的角色要分别为Alice、Bob，支持的隐私计算的算术符包括单不限于：**加(+)，减(-)，乘(\*)，除(/)，按位与(&)，按位或(|)，异或运算(^)，取模(%)，移位** 等。

下面以32位整型的隐私加法运算为例：

1. 声明32位有符号整型``隐私计算变量``

```cpp
platon::mpc::Integer v1(123, ALICE);//声明Alice 隐私计算变量
platon::mpc::Integer v2(456, BOB);//声明Bob 隐私计算变量
```

2. 隐私加法运算

```cpp
platon::mpc::Integer result = v1 + v2; //进行隐私加法运算
```

3. 获取结果值

```cpp
int plain_result = result.reveal_int();//Alice和Bob都获得计算结果579
```

**注意:** 

1. 隐私计算运算类型变量运算要求Alice和Bob在同类型、同长度的条件下进行，否则计算报错。

2. 隐私计算运算类型变量运算要求计算双方，一个为Alice角色，另一个为Bob角色，否则计算无法进行。


## 隐私计算对象

当前PlatON平台仅仅支持整型运算，即**platon::mpc::Integer**，作为隐私计算的实现对象。提供算术运算、绝对值、位运算等隐私安全计算接口。

### 接口

```cpp
namespace platon {
namespace mpc {
    class Integer : public Swappable<Integer>, public Comparable<Integer>
    {
            
        Integer(const int8_t& value, int party = PUBLIC);
        Integer(const int16_t& value, int party = PUBLIC);

        Integer(const int32_t& value, int party = PUBLIC);
        Integer(const int64_t& value, int party = PUBLIC);

        Integer(unsigned int length, const std::string& value, int party = PUBLIC);
        Integer(unsigned int length,  const void * b);

        ~Integer();

        //Comparable
        Bit geq(const Integer & rhs) const;
        Bit equal(const Integer & rhs) const;

        //Swappable
        Integer select(const Bit & sel, const Integer & rhs) const;
        Integer operator^(const Integer& rhs) const;

        int size() const;

        Integer abs() const;
        Integer& resize(int length, bool signed_extend = true);
        Integer modExp(Integer p, Integer q);
        Integer leading_zeros() const;
        Integer hamming_weight() const;

        Integer operator<<(int shamt)const;
        Integer operator>>(int shamt)const;
        Integer operator<<(const Integer& shamt)const;
        Integer operator>>(const Integer& shamt)const;

        Integer operator+(const Integer& rhs)const;
        Integer operator-(const Integer& rhs)const;
        Integer operator-()const;
        Integer operator*(const Integer& rhs)const;
        Integer operator/(const Integer& rhs)const;
        Integer operator%(const Integer& rhs)const;
        Integer operator&(const Integer& rhs)const;
        Integer operator|(const Integer& rhs)const;

        Bit& operator[](int index);
        const Bit & operator[](int index) const;
    };
}
}

```

## 隐私计算函数定义

**隐私计算函数定义**：

能够参与隐私计算的函数，输入参数为2个以上，参数1对应为Alice，参数2对应为Bob，其他参数为附加参数。

**函数定义原型**：

```cpp
return_type function_name(declare_type in1, declare_type in2, ...) 
```

**含义**：

```
return_type:   返回类型
declare_type: C++基本类型或Google Protobuf定义的类型
in1: Alice的输入
in2: Bob的输入
```

**注意**：
1. 隐私计算函数声明的输入参数类型和返回类型要求:
   - 基本类型: char, unsigned, int, short, long, char, float, double等 ;
   - 字符串： std::string ;
   - 用户自定义类型： Google Protocol Buffer定义的消息类型;

2. 隐私计算函数类型编码：
   - 返回值全部使用Google Protocol Buffer编码，包括基本类型，string，用户自定义类型
   - 输入参数全部使用使用Google Protocol Buffer编码，，包括基本类型，string，用户自定义类型 （使用java sdk外部可直接使用基本类型，无需显示打包为proto类型）

## 函数实例

下面定义一个隐私计算函数实例，并使用用户自定义类型（使用Google Protobuf规则声明）作为参数。

1. 定义用户自定类型Foo

```protobuf
message Foo {
    int32 item1;
    int32 item2;
    string info;
};
```

2. 定义一个实现取绝对值运算的函数，其参数如下：

```cpp
/**
* @param const Foo& in1  携带Alice对象信息的Foo类型in1
* @param int32_t in2     Bob输入的计算值
* @param const std::string&  附加计算信息字符串  
*/
```

Alice和Bob的输入值在隐私运算过程都不会泄露，最终获得计算后的Foo对象。

**完整代码如下：**

```cpp
/** 
* @brief 对Alice输入的Foo对象item1，item2字段分别和Bob输入值进行绝对值运算
* @param const Foo& in1      携带Alice对象信息的Foo类型in1
* @param int32_t in2         Bob输入的计算值
* @param const std::string&  附加计算信息字符串  
* @return 返回计算后的Foo结果对象
*/
Foo foo_abs(const Foo& in1, int32_t in2, const std::string& extra)
{
    Foo foo = in1;
    platon::mpc::Integer item1(in1.item1(), ALICE);//Alice输入item1
    platon::mpc::Integer item2(in1.item2(), ALICE);//Alice输入item2
    platon::mpc::Integer v2(in2, BOB);//Bob输入
    platon::mpc::Integer ret1 = (item1 - v2).abs();//隐私计算绝对值运算
    platon::mpc::Integer ret2 = (item2 - v2).abs();//隐私计算绝对值运算
    foo.set_item1(ret1.reveal_int());//更新item1
    foo.set_item2(ret2.reveal_int());//更新item2
    foo.set_info(extra);

    return foo;
}
```

3. 调用隐私运算实例

> 调用过程以Alice和Bob分别输入：{1000, 100}， 900进行 `foo_abs`  隐私计算为例：

***Alice*** 调用隐私运算代码如下：
```cpp
// 外部构建Alice对象
Foo alice;
alice.set_item1(1000);
alice.set_item2(100);

int in2 = 0;  //Bob输入对本地无意义
Foo result = foo_abs(alice, in2, "abs");  //参数1的值只有Alice知道；参数2对于Alice无意义，依赖隐私计算对端的Bob
```

***Bob*** 调用隐私运算如下：
```cpp
//Alice输入参数对本地Bob无意义，所以不用赋值
Foo alice;

int in2 = 900;  //外部构建Bob输入
Foo result = foo_abs(alice, in2, "abs");  //参数2的值只有Bob知道；参数1对于Bob无意义，依赖隐私计算对端的Alice， 
```

**可以发现**Alice和Bob调用同样的代码：**Foo result = foo_abs(alice, in2, "abs")**， 仅仅输入不一样，并且都只使用自己的输入参与两方计算，另外一个无关输入可以任意（这里默认为0），即可得到相同的结果。


## 隐私计算定制流程

接下来讲逐步介绍如何编写一个带自定义输入的隐私合约实例。具体内容将包括：
- 隐私合约编写环境搭建
- 隐私计算编写和编译
- 隐私计算数据接入程序
- 隐私合约的发布
- 隐私计算的任务发起
- 查询计算结果。

### 隐私计算编写和编译

隐私计算定义包含两部分：(1) 输入类型定义 (2) 算法实现。
输入类型使用内置类型和自定义类型（均为GoogleProtobuf编码）
算法实现：自己定义实现的隐私计算函数，使用隐私计算对象作为MPC计算承载体。

- **protobuf定义**：

```protobuf
message Foo {
	required int32 item1 = 1;
	required int32 item2 = 2;
	optional string info = 3;
}
```
保存protobuf定义为msg.pb文件，编译pb文件:

```bash
> protoc msg.pb --cpp_out=./
```
生成msg.pb.h头文件和msg.pb.cc。

- **隐私合约源码**:

编写隐私合约，包含pb生成的文件和platon_integer.h头文件，可以使用任意文本编辑器编写代码。
下面编写一个输入Foo对象中两个整数item1，item2和另一个输入整型取绝对值，得到一个新的Foo对象。

代码如下：

```cpp

    #include "msg.pb.h"
    #include "platon_integer.h"

    /** 
    * 对Alice输入的Foo对象item1，item2字段分别和Bob输入值进行绝对值运算，计算结果返回计算后的Foo对象
    */
    Foo foo_abs(const Foo& in1, int32_t in2, const std::string& extra)
    {
        Foo foo = in1;
        platon::mpc::Integer item1(in1.item1(), ALICE);//Alice输入item1
        platon::mpc::Integer item2(in1.item2(), ALICE);//Alice输入item2
        platon::mpc::Integer v2(in2, BOB);//Bob输入
        platon::mpc::Integer ret1 = (item1 - v2).abs();//隐私计算绝对值运算
        platon::mpc::Integer ret2 = (item2 - v2).abs();//隐私计算绝对值运算
        foo.set_item1(ret1.reveal_int());//更新item1
        foo.set_item2(ret2.reveal_int());//更新item2
        foo.set_infO(extra);

        return foo;
    }
```
保存为foo_sample.cpp


- **编译**

使用plang编译foo_sample.cpp。

配置命令参数文件：
```bash
config.json配置为：
{
     "invitor":"0x60ceca9c1290ee56b98d4e160ef0453f7c40d219",
     "parties":["0x60ceca9c1290ee56b98d4e160ef0453f7c40d219", "0x3771c08952f96e70af27324de11bb380ec388ec3"],
     "method-price":{"foo_abs":200},
     "profit-rules":{"0x60ceca9c1290ee56b98d4e160ef0453f7c40d219":1, "0x3771c08952f96e70af27324de11bb380ec388ec3":2},
     "urls":{"0x60ceca9c1290ee56b98d4e160ef0453f7c40d219":"DirectNodeServer:default -h 10.10.8.155 -p 10001", 
             "0x3771c08952f96e70af27324de11bb380ec388ec3":"DirectNodeServer:default -h 10.10.8.155 -p 10002"}
}
```

命令：

```bash
plang foo.proto foo_sample.cpp -config config.json
```
输出：
```
编译中间文件字： foo_sample.cpp.bc
隐私合约(wasm)： mpcc.cpp
JAVA数据接入代理代码： 隐私计算_foo_sample.java (位于code/java目录)
protobuf输出文件: msg.pb.h, msg.pb.cc
```
**plang**使用可以参考``plang编译器使用说明``。

### 范例1： 百万富翁问题

```cpp
#include "platon_integer.h"
/** 
* 对Alice输入的32位整型，Bob输入32位整型，Alice减去BOB
*/
int Millionaire(int32_t in1, int32_t in2, const std::string& category)
{
    platon::mpc::Integer item1(in1, ALICE);//Alice输入item1
    platon::mpc::Integer item2(in2, BOB);//Bob输入item2
    platon::mpc::Integer ret = (item1 - item2);//compare
    return ret.reveal_int() > 0 ? 1 : 0;//get the result
}
```