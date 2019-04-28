

首先Dapp是一种服务，最初在ETH上运行，现在大多数公链都支持此服务，HPB也同样支持，DAPP可以实现最终用户和提供商之间的直接交互（例如，在一些市场中连接买家和卖家，在文件存储中连接所有者和商店）。 HPB Dapps通常使用Javascript API通过HTML / Javascript Web应用程序与用户进行交互，以与HPB区块链进行通信。 Dapps通常在区块链上拥有自己的相关合约套件，用于编码业务逻辑并允许持久存储其共识关键状态。请记住，由于HPB网络上计算的冗余性，执行的GAS成本总是高于私有执行链。这激励了dapp开发人员限制他们执行的代码量以及他们存储在区块链上的数据量。

### Dapp目录

ETH Dapps列在各个开发阶段（概念，工作原型，实时/部署），如果您正在开发dapp，请考虑在这些列表中添加条目：

- [Ðapps的状态](http://dapps.ethercasts.com/)

所提供的分散服务覆盖范围广泛，包括金融，保险，预测市场，社交网络，分布式计算和存储，赌博，市场，物联网，治理，协作，开发和游戏。

- [最终可能会有哪些优秀的应用](https://www.reddit.com/r/ethereum/comments/2mnl7f/the_top_10_ether_dapps_of_2015/cm63nsf)

将来，dapps可能会在dapp浏览器中集成的dapp stores中分发。

### Dapp浏览器

- [Mist](https://github.com/ethereum/mist) - 当前主流的DAPP浏览器
- [Status](https://status.im/) - 移动版的ETH浏览器 (alpha)
- [MetaMask](https://metamask.io/) - 浏览器钱包插件. [Epicenter Bitcoin interview on github](https://www.reddit.com/r/ethereum/comments/3x97rg/aaron_davis_explains_the_differences_between/) 

### 开发者工具

Dapp开发需要了解Web3 Javascript API，JSON RPC API和Solidity编程语言。

**注意**

有一些开发工具可以帮助您利用下面列出的资源去开发，方便测试和部署dapps。

- [Web3 JavaScript API](https://github.com/wgllele/web3_for_hpb) - 这是JavaScript  SDK，用于连接HPB 节点。
- [JSON RPC API](https://open.hpb.io/#/about?id=9) - 这是JSON RPC 2.0的API，用来跟HPB 节点交互. 这个API主要是给 [Web3 JavaScript API](https://github.com/wgllele/web3_for_hpb)用.
- [HPB Web3j Java SDK](https://github.com/wgllele/web3-hpb)
- [Solidity Docs](https://solidity.readthedocs.org/en/latest/)  - Solidity是以太坊开发的智能合约语言，它编译为EVM（以太坊虚拟机）操作码。
- [Solium](https://github.com/duaraghav8/Solium/) - 严格遵守官方Solidity Style Guide规定的Solidity。
- HPB测试网络 - 测试网络帮助开发人员开发和测试HPB代码和网络交互，而无需在主网络上使用自己的HPB 代币，HPB 测试网络暂时没运行，敬请期待。
- [Dapp开发资源](http://ethdocs.org/en/latest/contracts-and-transactions/developer-tools.html#ide-or-development-framework)。这有助于您开发，调试和部署以太坊应用程序。

### Dapp开发资源

- [Smart contracts ELI5](https://www.reddit.com/r/ethereum/comments/2cbwak/ethereum_contracts_please_eli5/)
- <https://blog.slock.it/a-primer-to-the-decentralized-autonomous-organization-dao-69fb125bd3cd>
- [A 101 noob’s intro to programming smart contracts](https://www.reddit.com/r/ethereum/comments/44vs8b/a_101_noob_intro_to_programming_smart_contracts/)
- [Standardised contract APIs listing](https://www.reddit.com/r/ethereum/comments/3k3jha/reminder_standardized_contract_apis_listing/)

### 常见例子

- [example use of pricefeed - web3 script printing all account balances](https://gist.github.com/larspensjo/ffd2e4d41f739dc5af54)
- [Example Ethereum contracts](https://github.com/drupalnomad/ethereum-contracts)
- https://dappsforbeginners.wordpress.com/tutorials/your-first-dapp/
- https://github.com/ethereum/wiki/wiki/Dapp-Developer-Resources

### 教程

- [ETH 通用 Dapp 教程](https://ethereum.org/)
- [Dapps初学者教程系列](https://dappsforbeginners.wordpress.com/)
- [Eris’ Solidity Tutorial Series](https://docs.erisindustries.com/tutorials/solidity/)
- [Solidity高阶教程](https://github.com/androlo/solidity-workshop)
- <http://ethereumj.io/blog/2015/09/09/friendly-ether-bot/>
- <https://github.com/ConsenSys/ether-pudding>

### MIX-IDE

Mix是官方的以太坊IDE，同时也用于HPB的dapp开发，它允许开发人员在HPB区块链之上构建和部署合同和分散的应用程序。它包括Solidity源代码调试器的IDE /框架。

下面是用于编写dapps的常用开发框架和IDE。

- [Truffle](https://github.com/ConsenSys/truffle) - 是以太坊的开发环境，测试框架和资产管道。

- [Dapple](https://github.com/nexusdev/dapple) - Dapple是Solidity开发人员的工具，可帮助构建和管理类似以太坊区块链的复杂合同系统。

- [Populus](http://populus.readthedocs.org/en/latest/) -Populus是一个用python编写的智能合约开发框架。

- [Eris-PM](https://docs.erisindustries.com/documentation/eris-package-manager/) - Eris Package Manager在私人和公共链上部署和测试智能合约系统。

- [Embark](https://iurimatias.github.io/embark-framework/) - Embark是一个用JavaScript编写的Ðapp开发框架。

  