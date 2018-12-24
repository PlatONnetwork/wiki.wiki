# Wallet

## <a name="create_wallet"></a>How to create a wallet

1. On client’s [Wallet] home page, click [create Wallet], as shown below:
![Image text](./_platon-samurai-EN/image/Individual_wallet_creation.png)

2. The client switches to the [Create Individual Wallet] page, input [Name], and set the wallet’s [password], click [Create], as shown below:
   ![Image text](./_platon-samurai-EN/image/Individual_wallet_creation.png)

3. By default, the system generates a .json file under the local path:  C:/Users/Username/AppData/Roaming/PlatON/net_test/keystore/ (encrypted wallet file, default path, can be changed), and after success, switches to the page displaying ‘Create Individual Wallet Successfully’, and the information of [Name], [Address], [Public Key], [Signature Scheme], [private key] etc. as shown below:
   ![Image text](./_platon-samurai-EN/image/Wallet_success.png)

**Notes: Wallet safety**

1. *The wallet password is used for encrypting the wallet key file when creating the wallet. Be sure to keep in mind the wallet password, because the server won't store your password, and the lost wallet password will not be retrieved.*

2. *Disk damage, system reinstalling, or False deletion will result in the loss of .json file. Therefor, be sure to back up the encrypted .json file or the explaintest of private key, and ensure they won’t be stolen, deleted or lost. Once lost, the wallet would not be retrieved.*


## <a name="import_wallet"></a>How to import & restore a wallet
 After replacing the computer or reinstalling the system, it is necessary to import or restore the existing wallet to the new client. as follows: 

1. On client’s [Wallet] home page, click [Import Wallet], as shown below:
   ![Image text](./_platon-samurai-EN/image/Wallet_importation.png)

2. There are three ways to [Import Wallet]: Private Key (64 HEX), Keystore (.json) and Mnemonic Phrase. As shown below:
   ![Image text](./_platon-samurai-EN/image/Three_type_importation.png)

- **Private Key (64 HEX)**
Input the private key of the wallet, set [wallet name], [wallet password], click [Import], after succeeding, the new wallet imported will be displayed on the home page of [Wallet]. 
![Image text](./_platon-samurai-EN/image/Private_key_HEX.png)

- **Keystore（.json）方式**
Click [Keystore(.json)], click [Select File] to open local resource manager, select the saved .json file, and then input the wallet Password, click [import], after succeeding, the newly imported wallet will be displayed on the home page of [Wallet]. 
![Image text](./_platon-samurai-EN/image/Private_key_keystore.png)

- **Mnemonic Phrase**
Click [Mnemonic Phrase], input the wallet’s mnemonic phrase, set [wallet name], [wallet password], click [Import], after succeeding, the newly imported wallet will be displayed on the home page of [Wallet]. 
![Image text](./_platon-samurai-EN/image/Private_key_Mnemonic_phrase-cn.png)


## <a name="send_recv_atp"></a>How to send and receive funds
- **send funds**

1. Click [Send], the client switches to the page as shown below:
![Image text](./_platon-samurai-EN/image/Send_wallet.png)

2. Select the sender, and input the receiver’s Address, set [Amount] and [fee], click [send], and the dialogue box of confirmation pops up, as shown below:
   ![Image text](./_platon-samurai-EN/image/Send_confirm-wallet.png)

3. Input the sender’s [Wallet Password], click [Submit],thus the transaction is created, and the progress of the transaction can be viewed on the page of wallet details, as shown below:
   ![Image text](./_platon-samurai-EN/image/Wallet_detail_transactions.png)

- **Receive funds**

  Click [receive], the client switches to the page as shown below: 

    ![Image text](./_platon-samurai-EN/image/QR_code.png)

The page display the wallet’s [QR Code of Address], [Address], provide them to the sender if necessary.



