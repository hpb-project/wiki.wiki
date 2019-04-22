# HPB Dapps

First of all, Dapp is a service which originally runs on ETH. Now most public chains, including HPB, are compatible with this service. DAPP enables direct interaction between end-users and providers (for instance, connecting buyers and sellers in markets, as well as asset owners and stores in file storage). HPB Dapps typically use Javascript API to interact with users via an HTML/Javascript Web application, so as to communicate with the whole HPB blockchain. HPB Dapps typically have their own set of related contracts on the blockchain to encode business logic and allow persistent storage of its critical consensus state. Keep in mind that due to the computational redundancy on the HPB network, the cost of performing GAS is always higher than when it is performed on a private execution chain. This motivates dapp developers to limit the amount of lines of code they execute and the amount of data they store on the blockchain.

### Dapp directory

ETH Dapps lists various stages of development (concepts, working prototypes, real-time/deployment). If you are developing a dapp at the moment, do consider adding your own entries to these lists:

- [Status of Ðapps][1]

The distributed services offered cover a wide range of industries, including finance, insurance, forecasting markets, social networking, distributed computing and storage, gambling, marketing, internet of things, governance, collaboration, development and gaming.

- [What potentially excellent applications might come out of it][2]

In the future, dapps may be distributed in dapps stores in a dapp browser.

### Dapp browser

- [Mist][3] - Current mainstream DAPP browser
- [Status][4] - ETH browser (alpha) on a mobile device
- [MetaMask][5] - Browser wallet plugin. [Epicenter Bitcoin interview on github][6] 

### Developer’s Toolkit

Dapp development requires knowledge of such programming languages as Web3 Javascript API, JSON RPC and Solidity.

**Note**

The following developing tools might come in handy. 

- [Web3 JavaScript API][7] - JavaScript  SDK, used to connect HPB nodes.
- [JSON RPC API][8] - API for JSON RPC 2.0, used to interact with HPB nodes. This API is primarily designed for [Web3 JavaScript API][9].
- [HPB Web3j Java SDK][10]
- [Solidity Docs][11]  - Solidity is a smart contract language developed by Ethereum to compile codes into EVM (Ethereum Virtual Machine) opcodes.
- [Solium][12] - Strictly comply with Solidity as defined by the official Solidity Style Guide.
- HPB Test Network - The test network helps developers develop and test HPB codes and network interactions without having to use their own HPB tokens on the primary network. The HPB test network is temporarily out of service, so stay tuned.
- [Dapp developing resources][13]. This helps you develop, debug and deploy Ethereum applications.

### Dapp Developing Resources

- [Smart contracts ELI5][14]
- [https://blog.slock.it/a-primer-to-the-decentralized-autonomous-organization-dao-69fb125bd3cd][15]
- [A 101 noob’s intro to programming smart contracts][16]
- [Standardised contract APIs listing][17]

### Common Examples

- [example use of pricefeed - web3 script printing all account balances][18]
- [Example Ethereum contracts][19]
- https://dappsforbeginners.wordpress.com/tutorials/your-first-dapp/
- https://github.com/ethereum/wiki/wiki/Dapp-Developer-Resources

### Tutorial

- [ETH Dapp Universal Tutorial][20]
- [Beginners’ Guide to Dapps][21]
- [Eris’ Solidity Tutorial Series][22]
- [Advanced Course of Solidity][23]
- [http://ethereumj.io/blog/2015/09/09/friendly-ether-bot/][24]
- [https://github.com/ConsenSys/ether-pudding][25]

### MIX-IDE

Mix is the official Ethereum IDE and has also been used for HPB's dapp development. It allows developers to build and deploy contracts and distributed applications on HPB blockchain. It includes the IDE/Framework for the Solidity Source Code Debugger.

Below are some commonly used development frameworks and IDEs for dapps development.

- [Truffle][26] -Ethereum's development environment, test framework and asset pipeline.

- [Dapple][27] - a tool which helps Solidity developers build and manage complex contract systems like Ethereum blockchain

- [Populus][28] -a smart contract development framework written in python

- [Eris-PM][29] - For Eris Package Manager to deploy and test smart contract systems on private and public chains.

- [Embark][30] - a Ðapp development framework written in JavaScript.

   

[1]: http://dapps.ethercasts.com/
[2]: https://www.reddit.com/r/ethereum/comments/2mnl7f/the_top_10_ether_dapps_of_2015/cm63nsf
[3]: https://github.com/ethereum/mist
[4]: https://status.im/
[5]: https://metamask.io/
[6]: https://www.reddit.com/r/ethereum/comments/3x97rg/aaron_davis_explains_the_differences_between/
[7]: https://github.com/wgllele/web3_for_hpb
[8]: https://open.hpb.io/#/about?id=9
[9]: https://github.com/wgllele/web3_for_hpb
[10]: https://github.com/wgllele/web3-hpb
[11]: https://solidity.readthedocs.org/en/latest/
[12]: https://github.com/duaraghav8/Solium/
[13]: http://ethdocs.org/en/latest/contracts-and-transactions/developer-tools.html#ide-or-development-framework
[14]: https://www.reddit.com/r/ethereum/comments/2cbwak/ethereum_contracts_please_eli5/
[15]: https://blog.slock.it/a-primer-to-the-decentralized-autonomous-organization-dao-69fb125bd3cd
[16]: https://www.reddit.com/r/ethereum/comments/44vs8b/a_101_noob_intro_to_programming_smart_contracts/
[17]: https://www.reddit.com/r/ethereum/comments/3k3jha/reminder_standardized_contract_apis_listing/
[18]: https://gist.github.com/larspensjo/ffd2e4d41f739dc5af54
[19]: https://github.com/drupalnomad/ethereum-contracts
[20]: https://ethereum.org/
[21]: https://dappsforbeginners.wordpress.com/
[22]: https://docs.erisindustries.com/tutorials/solidity/
[23]: https://github.com/androlo/solidity-workshop
[24]: http://ethereumj.io/blog/2015/09/09/friendly-ether-bot/
[25]: https://github.com/ConsenSys/ether-pudding
[26]: https://github.com/ConsenSys/truffle
[27]: https://github.com/nexusdev/dapple
[28]: http://populus.readthedocs.org/en/latest/
[29]: https://docs.erisindustries.com/documentation/eris-package-manager/
[30]: https://iurimatias.github.io/embark-framework/

