#  PlatON网络初始化

## <a name="join_net"></a>怎么加入PlatON测试网络

1. 初次启动客户端时，客户端自动进入“网络配置”界面，选择“加入PlatON测试网络”，系统会自动启动测试网络节点进程，连接测试网络，同步区块交易数据。
![Image text](./_platon-samurai/image/Testnet-cn.png)

2. 进入“Welcome to PlatON samurai”界面，点击【进入】，完成操作。
![Image text](./_platon-samurai/image/Welcome_to_Samurai-cn.png)


## <a name="create_private"></a>如何创建并加入PlatON本地私用网络

### 创建私用网络

1. 初次启动客户端时，客户端自动进入“网络配置”界面，选择“配置PlatON私用网络”如下图所示：
![Image text](./_platon-samurai/image/private-net-cn.png)

2. 选择“创建PlatON私用网络”，配置创世区块信息（出块间隔建议在1-10s内），完成各个字段配置后，点击【创建创世区块】，如下图所示：
![Image text](./_platon-samurai/image/Genesis_Block-cn.png)

3. 创建钱包，完成各个字段配置后，点击【创建钱包并写入区块】，如下图所示：
![Image text](./_platon-samurai/image/Wallet_creation-cn.png)

4. 配置节点地址，至少配置4个节点，其中，节点1为当前您的节点，要求输入【节点1私钥】、【节点1IP】、【节点1端口】；节点2、3、4...n为其他加入网络的节点，要求输入【节点n公钥】、【节点n IP】、【节点n端口】；点击【初始及启动节点】，初始化创世区块数据并启动节点，如下图所示：
![Image text](./_platon-samurai/image/Set_nodes-cn.png)

5. 私用网络创建完成后，在创建成功页面导出节点静态文件。
![Image text](./_platon-samurai/image/Private-net_success-cn.png)

### 加入私用网络

在PlatON本地私有网络搭建成功后，将创建的PlatON私有网络的静态节点文件发送给加入用户，用户根据以下流程就可以加入到您创建的PlatON网络中。

1. 启动客户端，客户端自动进入“网络配置”界面，选择“配置PlatON私用网络”，如下图所示：
![Image text](./_platon-samurai/image/private-net-cn.png)

2. 选择“加入PlatON私用网络”，点击“导入静态节点文件”图标，选择静态节点文件，点击【下一步】，如下图所示：
![Image text](./_platon-samurai/image/Static_node-cn.png)

3. 配置节点地址，输入您的加入节点信息：【节点私钥】、【节点IP】、【节点端口】，点击【加入并启动节点】，配置完成，系统会自动启动节点进程，连接该私有网络，同步区块交易数据。
![Image text](./_platon-samurai/image/Add_net_address-cn.png)

