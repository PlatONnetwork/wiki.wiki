> Applications with native performance built with WebAssembly.

## <a name="what_is_msc"></a>What is wasm contract and it’s usage
Wasm contracts are applications built with WebAssembly and deployed on PlatON, With whose code being submitted to PlatON through Samurai, the user can publish services directly.


## <a name="how_to_deploy"></a>How to deploy a contract

1. On the [Contracts] page, click [Deploy Contract], as shown below:
![Image text](./_platon-samurai-EN/image/Contract_deploy.png)

2. The client switches to [Deploy Contract] page, select the sender (From which wallet), and input the [Amount] of of funds(Non essential item), import [Contract Bytecode] and [Contract ABI(Interface)], set [Fee], click [Deploy], as shown below:
   ![Image text](./_platon-samurai-EN/image/Contract_info_input.png)

3. In the dialogue box of confirmation that pops up，input the sender’s [Wallet Password], click [Submit], and the Contract starts to be written in the blocks.
   ![Image text](./_platon-samurai-EN/image/Contract_creation_confirm.png)

**Note : Contract Bytecode**

*Wasm contract can be written with the contract development framework (reference [link to be confirmed]). After compiling, you can get a binary code file suffixed with .wasm, which is an executable instruction of the virtual machine, and the execution of the contract logic is completed by instruction sets on the virtual machine.*

**Note: Contract ABI (Interface)**

*After the contract being compiled, an ABI file suffixed with .json will also be generated. ABI is the abbreviation of Application Binary Interface, which can be understood as a contract interface description. after the contract being compiled, its corresponding ABI is also formed. ABI is somewhat similar to the interface definition in the program, describing the field name, field type, method name, parameter name, parameter type, method return value type etc.*

## <a name="how_to_add"></a>How to add a contract that has been created 
After a contract being created by someone, you can add it to your client for Observation and operation, the steps are as below.

1. On the [contract] page, click [Watch Contract], as shown below:
![Image text](./_platon-samurai-EN/image/Add_contract.png)

2. The client switches to [Watch Contract] page, input [Contract Name], [Contract Address], [Contract ABI (Interface)], click [Add], as shown below:
   ![Image text](./_platon-samurai-EN/image/Add_contract_info.png)

3. Operation completed, and the newly added contract can be displayed on the home page of [Contract]. 


## <a name="how_to_run"></a>How to execute a contract

1. On the home page of [Contract], click a created contract, the client switches to [Contract Information] page, as shown below:
    ![Image text](./_platon-samurai-EN/image/Select_contract.png)![Image text](./_platon-samurai-EN/image/Contract_detail.png)



2. Select the function of contract to be executed, input relevant parameters, selected the Executor, click [Execute], as shown below:
   ![Image text](./_platon-samurai-EN/image/Execution_set.png)

3. The dialogue box of confirmation pops up, input Executor’s [Wallet Password], the contract’s function start to be executed.
   ![Image text](./_platon-samurai-EN/image/Execute_Contract.png)



