
### 1.HPB是什么？

在你开发HPB 应用之前，我想为您简单介绍下HPB芯链，具体请看[HPB是什么](https://github.com/hpb-project/wiki/wiki/HPB-%E6%98%AF%E4%BB%80%E4%B9%88%EF%BC%9F).

### 2.如何获得HPB代码？

HPB代码已经开放，如若您想查看HPB源码，请登陆[Github](https://github.com/hpb-project).

### 3.HPB节点介绍？

从开发者的角度来说，HPB节点分为主网的维护节点，运行BOE板卡，第一阶段为150个节点，这些节点会参与交易的打包出块验签，其他则为开发者常用的同步节点。

对于开发者来说，通常来说我们只需要同步节点就可以了，并不需要BOE板卡，下文会介绍如何建立开发者节点。

### 4.HPB的共识选举机制？

如果您想深入研究HPB的代码，请先阅读下这篇文章，简要的介绍了HPB的选举共识机制.

[HPB共识选举机制描述](https://github.com/hpb-project/wiki/wiki/HPB%E5%85%B1%E8%AF%86%E7%AE%97%E6%B3%95%E9%80%89%E4%B8%BE%E6%9C%BA%E5%88%B6%E6%8F%8F%E8%BF%B0)

### 5.如何维护HPB高性能节点？

加入您是HPB的HP节点，对于对于节点的安装维护有需求，请看这几篇文章:

[HPB BOE100 Installation Manual](https://github.com/hpb-project/go-hpb/wiki/HPB-BOE-100-Installation-Guide)

[HPB 节点服务器加固指南](https://github.com/hpb-project/wiki/wiki/%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%AE%89%E5%85%A8%E5%8A%A0%E5%9B%BA%E6%8C%87%E5%8D%97)

[HPB主网用户手册](https://github.com/hpb-project/manual)

### 6.如何连接到HPB网络？

针对开发者的需求，我们准备了以下几篇文章，你无论按照哪一个文档都可以在本地建立开发者节点，开发者节点并不需要BOE板卡。

[HPB开发者节点搭建指南](https://github.com/hpb-project/wiki/wiki/HPB%E5%BC%80%E5%8F%91%E8%8A%82%E7%82%B9%E6%90%AD%E5%BB%BA%E6%8C%87%E5%AF%BC)

[如何通过Docker搭建HPB开发者节点](https://github.com/hpb-project/wiki/wiki/%E5%A6%82%E4%BD%95%E9%80%9A%E8%BF%87docker%E5%BF%AB%E9%80%9F%E6%90%AD%E5%BB%BAHPB%E5%85%A8%E8%8A%82%E7%82%B9)



### 7.如何跟HPB主网交互？

- [Web3 JavaScript API](https://github.com/wgllele/web3_for_hpb) - 这是JavaScript SDK，用于连接HPB 节点。
- [JSON RPC API](https://github.com/hpb-project/wiki/wiki/JSON-RPC-API-Index) - 这是JSON RPC 2.0的API，用来跟HPB 节点交互. 这个API主要是给 [Web3 JavaScript API](https://github.com/wgllele/web3_for_hpb)用.
- [HPB Web3j Java SDK](https://github.com/wgllele/web3-hpb).
- 其他SDK正在开发中.

 

### 8.HPB智能合约？

HPB的智能合约遵循ETH的框架，如果你想了解更多，请参考这篇文章[HPB Dapps](https://github.com/hpb-project/wiki/wiki/HPB-Dapps-%E4%BB%8B%E7%BB%8D)



### 9.如何建立HPB私有链

如果你想用HPB的代码创建一个私有链，并在其上开发DAPP，这是非常方便的，我们为你准备了这篇文章

[HPB私链搭建教程](https://github.com/hpb-project/wiki/wiki/HPB%E7%A7%81%E9%93%BE%E6%90%AD%E5%BB%BA%E6%95%99%E7%A8%8B)，请参考它搭建你的专属开发环境。



### 10.HPB DAPP 案例

我们会尽可能的为您提供更多的开发案例以供参考，开发文档持续撰写中，请稍后!

E.g: [Java最佳开发实践](https://github.com/hpb-project/wiki/wiki/HPB%E4%B8%BB%E7%BD%91%E6%8E%A5%E5%85%A5%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5%E4%B9%8BJava%E7%89%88)

E.g: [JS最佳开发实践](https://github.com/hpb-project/wiki/wiki/HPB%E4%B8%BB%E7%BD%91%E6%8E%A5%E5%85%A5%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5%E4%B9%8BJS%E7%89%88)

E.g: [以太坊DAPP到HPB区块链的平滑迁移案例](https://github.com/hpb-project/wiki/wiki/%E4%BB%A5%E5%A4%AA%E5%9D%8ADAPP%E5%88%B0HPB%E5%8C%BA%E5%9D%97%E9%93%BE%E7%9A%84%E5%B9%B3%E6%BB%91%E8%BF%81%E7%A7%BB%E6%A1%88%E4%BE%8B)

如果您有兴趣参与其中，也请一并加入我们的队伍，请访问我们的开发者论坛[板块](http://blockgeek.com/c/hpb).



### 11.钱包开发系列



现在HPB的开发者们已经准备了一些列的文章，如果您有兴趣，请参考此链接！
- [HPB钱包开发简介](https://github.com/hpb-project/wiki/wiki/HPB%E9%92%B1%E5%8C%85%E5%BC%80%E5%8F%91%E7%AE%80%E4%BB%8B)
- [HPB钱包开发之Xcode集成](https://github.com/hpb-project/wiki/wiki/HPB%E9%92%B1%E5%8C%85%E5%BC%80%E5%8F%91%E4%B9%8BXcode%E9%9B%86%E6%88%90)
- [HPB钱包开发之创建钱包](https://github.com/hpb-project/wiki/wiki/HPB%E9%92%B1%E5%8C%85%E5%BC%80%E5%8F%91%E4%B9%8B%E5%88%9B%E5%BB%BA%E9%92%B1%E5%8C%85)
- [HPB钱包开发之助记词生成](https://github.com/hpb-project/wiki/wiki/HPB%E9%92%B1%E5%8C%85%E5%BC%80%E5%8F%91%E4%B9%8B%E5%8A%A9%E8%AE%B0%E8%AF%8D%E7%94%9F%E6%88%90)
- [HPB钱包与中间件接口](https://github.com/hpb-project/wiki/wiki/HPB%E9%92%B1%E5%8C%85%E4%B8%8E%E4%B8%AD%E9%97%B4%E4%BB%B6%E6%8E%A5%E5%8F%A3)


### 12.如何加入HPB测试链？

测试链正在部署中，请耐心等待。



### 13.HPB开发者Bounty系统

现在HPB正在邀请社区开发者加入我们的行列，共同维护HPB代码，现在已经release了开发者Bounty系统，你可以开发各种插件，例如 Ruby SDK, C++ SDK,Remix plugin等，同时会提供技术支持和丰厚的开发奖励，请访问 [HPB Bounty 系统](https://www.hpb.io/bounty).



欢迎加入区块链之旅 ！

