## Introduction

This document provides a step by step guide how smart contract coding based DApp can be easily created on HPB blockchain.

The transmission procedure includes 5 steps:

1. Develop ERC20 smart contract
2. Compile smart contract code with Remix
3. Deploy HPB smart contract using myhpbwallet.com
4. Invoke HPB Java SDK or Web3js to deploy the HPB smart contract
5. Summary



## 1.   Develop ERC20 smart contract（solidity coding）

Users can develop their own smart contract by using Solidity code by following the  [HPB DApp development guide](https://github.com/hpb-project/wiki/wiki/HPB-Dapps). It’s also possible to customize an existing ERC20 token such as https://etherscan.io/address/0x38c6a68304cdefb9bec48bbfaaba5c5b47818bb2#code

 

## 2.   Compile Source Code with Remix

Once you have the code, press Start to compile, and once compiled press “Details”.

![img](https://github.com/BlockGeekOrg/blockchain-courses/blob/master/2.1.png?raw=true)

In the details window, copy the Object part (excluding the “ characters at the beginning and end).

![](https://github.com/BlockGeekOrg/blockchain-courses/blob/master/2.2.png?raw=true)

## 3.   Deploy HPB smart contract using myhpbwallet.com

Visit https://myhpbwallet.com and click on the Contract links. Next click on “Deploy Contract”, and paste the Byte Code into the window. Gas Limit should be set automatically. Be careful not to alter it to a lower price, as the contract creation is then likely to fail. Select which way to sign the contract creation, for example with a Ledger or private key.

![img](https://github.com/BlockGeekOrg/blockchain-courses/blob/master/2.3.png?raw=true)

Once the transaction is transferred to the network, you will see a green section at the bottom of the webpage. Make sure you copy the address, as this is your contract address. Next Click on the “Access Wallet” link, and authenticate with your wallet. There you can press the “Add Custom Token”. Input the contract address copied earlier, the symbol you have chosen for your token , and the decimals in your token. If something went wrong you can look at your address on https://hpbscan.org and view your last transaction and see if the creation failed (most likely due to too low Gas Limit).

![img](https://github.com/BlockGeekOrg/blockchain-courses/blob/master/2.5.png?raw=true)

 

You will now be able to see the amount of tokens you are holding in your wallet on the right side. ![img](https://github.com/BlockGeekOrg/blockchain-courses/blob/master/2.6.png?raw=true)

 

## 4.   Deploy the contract to the HPB blockchain via the HPB version of the [JavaSDK](https://github.com/wgllele/web3-hpb)/[Web3js](https://github.com/wgllele/web3_for_hpb) and then call the smart contract

Run smart contracts by generating java wrapper classes corresponding to the contracts.

Create new HPBToken.abi and HPBToken.bin files and copy the aforementioned abi and bin codes to corresponding files.

```java
Introduce java SDk of HPB

<dependency>

    <groupId>io.hpb.web3</groupId>

    <artifactId>web3-hpb</artifactId>

    <version>1.2.0</version>

</dependency> 

//Creat new generation contract wrapper class GenContract

import java.util.Arrays;

import io.hpb.web3.codegen.SolidityFunctionWrapperGenerator;

public class GenContract {

    public static void main(String[] args) {

        try {

            String SOLIDITY_TYPES_ARG = "--solidityTypes";

            String packageName = "io.hpb.web3.contracts";

            String outDirPath = "D:/contracts/java/";

            String binDirPath = "D:/contracts/HPBToken.bin";

            String abiDirPath = "D:/contracts/HPBToken.abi";

            SolidityFunctionWrapperGenerator.main(Arrays.asList(SOLIDITY_TYPES_ARG, binDirPath, abiDirPath,"-p", packageName, "-o", outDirPath).toArray(new String[0]));

        } catch (Exception e) {

            e.printStackTrace();
        }

}
```

//Generated class being HPBToken.java

```java
//Delete all construct methods

protected HPBToken(String contractAddress, Web3 web3, Credentials credentials,BigInteger gasPrice, BigInteger gasLimit) {

        super(BINARY, contractAddress, web3, credentials, gasPrice, gasLimit);

}

protected HPBToken(String contractAddress, Web3 web3, TransactionManager transactionManager,BigInteger gasPrice, BigInteger gasLimit) {

        super(BINARY, contractAddress, web3, transactionManager, gasPrice, gasLimit);

}

//Add new construc methods

protected HPBToken(String contractAddress, Web3 web3, Credentials credentials,BigInteger gasPrice, BigInteger gasLimit) {

       super(BINARY, contractAddress, web3, new RawTransactionManager(web3, credentials), new StaticGasProvider(gasPrice, gasLimit));

}

protected HPBToken(String contractAddress, Web3 web3, TransactionManager transactionManager,BigInteger gasPrice, BigInteger gasLimit) { 

       super(BINARY, contractAddress, web3, transactionManager, new StaticGasProvider(gasPrice, gasLimit));

}

protected HPBToken(String contractAddress, Web3 web3, TransactionManager transactionManager,ContractGasProvider gasProvider) {

       super(BINARY, contractAddress, web3, transactionManager, gasProvider);

}

```

## 4.   Release and call the new smart contract of this particular DApp via the HPB versions of [JavaSDK](https://github.com/wgllele/web3-hpb)/[Web3js](https://github.com/wgllele/web3_for_hpb).

```java

private static final int WEB3J_TIMEOUT = 800;

    public static void main(String[] args) throws Exception{

        BigInteger gasPrice = Convert.toWei("18", Convert.Unit.GWEI).toBigInteger();

        BigInteger gasLimit = new BigInteger("99000000");

        Credentials credentials = WalletUtils.loadCredentials(password,keyStorePath);

        Web3Service web3Service = buildService(clientAddress);

        Admin admin = Admin.build(web3Service);

        RawTransactionManager transactionManager=new RawTransactionManager(admin, credentials, ChainId.MAINNET);

        Address _target=new Address(address);

        HPBToken hpbTokenDeploy = HPBToken.deploy(admin, transactionManager, gasPrice, gasLimit, _target).

        sendAsync().get(WEB3J_TIMEOUT, TimeUnit.MINUTES);

        String contractAddress=hpbTokenDeploy.getContractAddress();

        log.info("publish the smart contract："+contractAddress);

        HPBToken hpbToken = HPBToken.load(contractAddress, admin, transactionManager, gasPrice, gasLimit);

        Bool bool = hpbToken.saleStarted().sendAsync().get(WEB3J_TIMEOUT, TimeUnit.MINUTES);

        log.info(bool);

        TransactionReceipt receipt = hpbToken.transfer(new Address("0x09fe745cff05b35cb06da6768586279018c08d7f"), new Uint256(Convert.toWei("10", Convert.Unit.HPB).toBigInteger())).sendAsync().get(WEB3J_TIMEOUT, TimeUnit.MINUTES);

        log.info(receipt.isStatusOK());

        }

        private static Web3Service buildService(String clientAddress) {

            Web3Service Web3Service;

               if (clientAddress == null || clientAddress.equals("")) {

                   Web3Service = new HttpService(createOkHttpClient());

                } else if (clientAddress.startsWith("http")) {

                   Web3Service = new HttpService(clientAddress,       createOkHttpClient(), false);

                } else if (System.getProperty("os.name").toLowerCase().startsWith("win")) {

                   Web3Service = new WindowsIpcService(clientAddress);

                } else {

                   Web3Service = new UnixIpcService(clientAddress);

                }
                   return Web3Service;

                }

           private static OkHttpClient createOkHttpClient() {

               OkHttpClient.Builder builder = new OkHttpClient.Builder();

               configureLogging(builder);

               configureTimeouts(builder);

               return builder.build();

           }
                  
           private static void configureTimeouts(OkHttpClient.Builder builder) {

                builder.connectTimeout(WEB3J_TIMEOUT, TimeUnit.SECONDS);

                builder.readTimeout(WEB3J_TIMEOUT, TimeUnit.SECONDS); 
                // Sets the socket timeout too

                builder.writeTimeout(WEB3J_TIMEOUT, TimeUnit.SECONDS);

            }
                  
            private static void configureLogging(OkHttpClient.Builder builder) {

                if (log.isDebugEnabled()) {

                    HttpLoggingInterceptor logging = new HttpLoggingInterceptor(log::debug);
                    
                    logging.setLevel(HttpLoggingInterceptor.Level.BODY);

                    builder.addInterceptor(logging);

                 }

             }
```

## 5.   Summary

Creating contracts based DApps can very easily be created and deployed on the High Performance Blockchain by following a similar process as on Ethereum’s ERC20 network: develop the source codes, compile with remix, deploy on myhpbwallet.com or copy corresponding bin and abi files, and release and call the new smart contract of this particular DApp via the HPB versions of JavaSDK or Web3js.