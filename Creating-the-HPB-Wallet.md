# Creating the Wallet

## 1 Basic Concepts

### 1.1 What Constitutes an Account?

A wallet address represents an account, the address being the ID of the account, which is also the last 20 bytes of the account’s public key (often starting with an Ox, for instance, 0xed37f755e56b1d49642dce8ff2b788ae33263c94\`). Each account has a pair of keys, one Private Key and one Public Key. The accounts are indexed by the address, and the address is in turn derived from the public key, taking the last 20 bytes of it. 

### 1.2 Private Key, Public Key and Address

1. Create a private key first, composed of random 256bit. 
2. Create the public key by mapping the private key using an elliptic curve signature encryption algorithm  `elliptic curve cryptography`. A private key can only map one public key.
3. The address is calculated by the SHA-3 encrypted hash algorithm using the lower 160 bits of the public key.

### 1.3 Keystore Files

Keystore files are in JSON format: 

```
{  
   "address":"0xed37f755e56b1d49642dce8ff2b788ae33263c94",
   "crypto":{  
      "cipher":"aes-128-ctr",
      "ciphertext":"41c14f88ec8f35c9fe57cd39121a76c2dadbd82ea8fec59866468bc0d7371f2e",
      "cipherparams":{  
         "iv":"43443bf394e8f6ebcc687e13bc0effb9"
      },
      "kdf":"scrypt",
      "kdfparams":{  
         "dklen":32,
         "n":262144,
         "p":1,
         "r":8,
         "salt":"aaef6847d09cb1e9f5ceadaf5865d96a7493df1cae146b24e31092cc0a7844af"
      },
      "mac":"5e9781c587db5795c6d41cb4f001bf086cc3db33b6e7eefcc2ef472145e76821"
   },
   "id":"bcd61a88-283f-4d81-8457-30ec9c11521f",
   "version":3
}
```



Through the contents of the keystore files, one can see that it includes information about private key encryption:

- address: address of the account at hand
- cipher：encryption uses the AES-128-CTR algorithm^4
- ciphertext：encrypted ciphertext 
- cipherparams：related parameters required for AES-128-CTR algorithm encryption
- kdf：secret key generation function for encryption of keystore files with passwords.
- kdfparams：parameters need for kdf algorithm 
- mac：encoding to verify the passwords. 

## 2 Create Coding

### 2.1 Create an EthereumKeystoreV3 Object

Find the `EthereumKeystoreV3.swift` file in the web3siwft folder, then create an EthereumKeystoreV3 object. Construct the function generation object:

```
    //Generate private key randomly
    public init? (password: String = "BANKEXFOUNDATION") 
     
    //Specified private key   
    public init? (privateKey: Data, password: String = "BANKEXFOUNDATION") 
```



Adopt the `encryptDataToStorage` method to assign a value to keystoreParams via ECC.



### 2.2 Create kstore Files and Save Locally 

Encode the attributes of  `keystoreParams` in EthereumKeystoreV3 and save the file locally. 

Needed codes:

```
    static func generateKstoreFileBy(_ privateKey: Data,password: String,complete: ((String,String)->Void)?) 
       -> WalletManagerResult{
        
        guard let ethereumKeystore = try? EthereumKeystoreV3(privateKey: privateKey, password: password),let ks = ethereumKeystore else{
            return WalletManagerResult(false,"create Keystore file fault")
        }
        guard  let keydata = try? JSONEncoder().encode(ks.keystoreParams)
            else{
            return WalletManagerResult(false,"get Keystore file fault")
        }
        guard let adress = ks.getAddress() else{
           return WalletManagerResult(false,"get Keystore file fault")
        }
        //create normal keystore file
        let filename = HPBFileManager.generateFileName(address: adress.addressData)
        if FileManager.default.createFile(atPath: HPBFileManager.getKstoreDirectory() + filename, contents: keydata, attributes: nil){
            complete?(filename,adress.address.lowercased())
            return WalletManagerResult(true,nil)
        }else{
            return  WalletManagerResult(false,"cerate Keystore file fault")
        }
    }
```

Thus, a new account is successfully created. The keystore file is an encrypted private key and can only be used with the password.

--
In the next chapter, generation and backup of Mnemonics will be explained. 

