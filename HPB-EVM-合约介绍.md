## 合约是是什么?

契约是代码（其功能）和数据（其状态）的集合，它位于以太坊区块链的特定地址。 合同帐户能够在它们之间传递消息以及实际上进行图灵完整计算。 合同以区块链为特色，是以太坊特定的二进制格式生成，称为以太坊虚拟机（EVM）字节码，现在HPB芯链在上层也用ETH同样的架构，这篇文章技术介绍基本的合约理念！

合约通常用一些高级语言（如Solidity）编写，然后编译成字节码以上传到区块链中。



还存在其他语言，特别是Serpent和LLL，这篇文档的[以太坊高级语言部分](http://ethdocs.org/en/latest/contracts-and-transactions/contracts.html#ethereum-high-level-languages)对此进行了进一步描述。

[Dapp开发资源](http://ethdocs.org/en/latest/contracts-and-transactions/developer-tools.html#ide-or-development-framework)列出了集成开发环境，开发者工具可帮助您使用这些语言，并提供测试和部署等功能。

## EVM 高阶语言

最早的合约以区块链的形式存在于以太坊特定的二进制格式（EVM字节码）中，由以太坊虚拟机（EVM）执行。 但是，合同通常使用更高级别的语言编写，然后使用EVM编译器编译为字节代码以部署到区块链。

以下是开发人员可以用来为以太坊编写智能合约的不同高级语言。

### Solidity

Solidity是一种类似于JavaScript的语言，它允许您开发合同并编译为EVM字节码。 它目前是EVM开发的旗舰语言，也是最受欢迎的语言。

- [Solidity Documentation](http://solidity.readthedocs.org/en/latest/) - Solidity是用于编写合同的旗舰以太坊高级语言。
- [Solidity online realtime compiler](http://ethereum.github.io/browser-solidity/)
- [Standardized Contract APIs](https://github.com/ethereum/wiki/wiki/Standardized_Contract_APIs)
- [Useful Ðapp Patterns](https://github.com/ethereum/wiki/wiki/Useful-%C3%90app-Patterns) - 代码片段对Ðapp开发很有用。

### Serpent

Serpent是一种类似于Python的语言，可用于开发合约并编译为EVM字节码。 它旨在最大限度地简洁，将低级语言的许多效率优势与编程风格的易用性结合起来，同时为合约编程添加特殊的域功能。 Serpent使用LLL编译。

- [Serpent on the ethereum wiki](https://github.com/ethereum/wiki/wiki/Serpent)
- [Serpent EVM compiler](https://github.com/ethereum/serpent)

### LLL

[Lisp Like Language (LLL)](https://github.com/ethereum/libethereum/tree/develop/liblll) 是一种类似于汇编的低级语言。 它意味着非常简单和简约; 基本上只是在EVM中直接编码的一个小包装器。

- [LIBLLL in GitHub](https://github.com/ethereum/libethereum/tree/develop/liblll)
- [Examples of LLL](https://www.reddit.com/r/ethereum/comments/3secu1/anyone_have_a_copy_of_the_old_lll_tutorials/)

### Mutan (deprecated)

[Mutan](https://github.com/obscuren/mutan) 是由Jeffrey Wilcke设计和开发的静态类型C语言, 它不再维护。

## 开发一个合约吧

没有Hello World计划，任何语言都不会完整。 在以太坊环境中运行，Solidity没有明显的“输出”字符串的方法。 我们最接近的是使用日志事件将字符串放入区块链中：

```
contract HelloWorld {
        event Print(string out);
        function() { Print("Hello, World!"); }
}
```

此合约将在每次执行时使用参数“Hello，World！”在Print类型的区块链上创建一个日志条目。

还可以看这些文档

[Solidity docs](https://solidity.readthedocs.org/en/latest/) 里面有过多的关于如何写合约的代码例子。

## 编译一个合约

可靠性合同的汇编可以通过许多机制来完成。

- Using the `solc` compiler via the command line.
- Using `web3.eth.compile.solidity` in the javascript console provided by `geth` or `eth` (This still requires the `solc` compiler to be installed).
- The [online Solidity realtime compiler](https://ethereum.github.io/browser-solidity/).
- The [Meteor dapp Cosmo for building solidity contracts](https://github.com/SilentCicero/meteor-dapp-cosmo).
- The [Mix IDE](https://github.com/ethereum/wiki/wiki/Mix:-The-DApp-IDE).
- The [Ethereum Wallet](https://github.com/ethereum/mist/releases).

注意：

更多的关于编译的合约code可以在这里 [这里](https://solidity.readthedocs.org/en/latest/frequently-asked-questions.html#how-do-i-compile-contracts)发现.

### 在geth中设置solidity编译器

如果启动geth节点，则可以检查哪些编译器可用。

```
> web3.eth.getCompilers();
["lll", "solidity", "serpent"]
```

此命令返回一个字符串数组，指示当前可用的编译器。

注意：

这个 `solc` 编译器用这个去编译 `cpp-ethereum`. 或者这样, 看这段例子 [build it yourself](https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum).

如果您的`solc`可执行文件位于非标准位置，则可以使用`--solc`标志指定`solcexecutable`的自定义路径。

```
$ geth --solc /usr/local/bin/solc
```

或者，您可以通过控制台在运行时设置此选项：

```
> admin.setSolc("/usr/local/bin/solc")
solc, the solidity compiler commandline interface
Version: 0.2.2-02bb315d/.-Darwin/appleclang/JIT linked to libethereum-1.2.0-8007cef0/.-Darwin/appleclang/JIT
path: /usr/local/bin/solc
```

### 编译一个简单的合约

让我们编译一段简单的合约代码:

```
> source = "contract test { function multiply(uint a) returns(uint d) { return a * 7; } }"
```

此契约提供单个方法->乘法，使用正整数`a`调用并返回`a* 7`,您已准备好使用[eth.compile.solidity()](https://github.com/ethereum/wiki/wiki/JavaScript-API#web3ethcompilesolidity)在`geth` JS控制台中编译solidity代码：

```
> contract = eth.compile.solidity(source).test
{
  code: '605280600c6000396000f3006000357c010000000000000000000000000000000000000000000000000000000090048063c6888fa114602e57005b60376004356041565b8060005260206000f35b6000600782029050604d565b91905056',
  info: {
    language: 'Solidity',
    languageVersion: '0',
    compilerVersion: '0.9.13',
    abiDefinition: [{
      constant: false,
      inputs: [{
        name: 'a',
        type: 'uint256'
      } ],
      name: 'multiply',
      outputs: [{
        name: 'd',
        type: 'uint256'
      } ],
      type: 'function'
    } ],
    userDoc: {
      methods: {
      }
    },
    developerDoc: {
      methods: {
      }
    },
    source: 'contract test { function multiply(uint a) returns(uint d) { return a * 7; } }'
  }
}
```

注意：

编译器也可以通过[RPC](https://open.hpb.io/#/about?id=9)获得，也可以通过[web3.javasdk](https://github.com/wgllele/web3-hpb)连接到任何通过RPC / IPC连接到geth的浏览器Ðapp。

以下示例显示如何通过JSON-RPC连接geth以使用编译器。

```
$ geth --datadir ~/eth/ --loglevel 6 --logtostderr=true --rpc --rpcport 8100 --rpccorsdomain '*' --mine console  2>> ~/eth/eth.log
$ curl -X POST --data '{"jsonrpc":"2.0","method":"eth_compileSolidity","params":["contract test { function multiply(uint a) returns(uint d) { return a * 7; } }"],"id":1}' http://127.0.0.1:8100
```

一个源的编译器输出将为您提供合约对象，每个合约对象代表一个合约。 `eth.compile.solidity`的实际返回值是合约名称到合约对象对的映射。 由于我们的合约名称是`test`，`eth.compile.solidity（source）.test`将为您提供包含以下字段的测试合同的合同对象：

- `code`

  编译好的 EVM 字节码

- `info`

  编译器的其他元数据输出

- `source`

  源代码

- `language`

  编写合约的语言 (Solidity, Serpent, LLL)

- `languageVersion`

  合约语言版本

- `compilerVersion`

  编译合约时的solidity编译器版本

- `abiDefinition`

  The [Application Binary Interface Definition](https://github.com/ethereum/wiki/wiki/Ethereum-Contract-ABI)

- `userDoc`

  用户手册 [NatSpec Doc](https://github.com/ethereum/wiki/wiki/Ethereum-Natural-Specification-Format) 

- `developerDoc`

  开发者手册[NatSpec Doc](https://github.com/ethereum/wiki/wiki/Ethereum-Natural-Specification-Format) .

编译器输出的结构（代码和信息）反映了两种截然不同的部署路径。 已编译的EVM代码通过合约创建事务发送到区块链，而其余（信息）将理想地作为可公开验证的元数据部署在分散的云上，以补充区块链上的代码。

如果您的源码包含多个合同，则输出将包含每个合同的条目，可以使用合同名称作为属性名称检索相应的合同信息对象。 您可以通过检查最新的GlobalRegistrar代码来尝试此操作：

```
contracts = eth.compile.solidity(globalRegistrarSrc)
```

## 创建和部署一个合约

在开始此部分之前，请确保您拥有未锁定的帐户以及一些资金。

现在，您将区块链上的合约创建为空地址，并将上一节中的EVM代码作为数据。

如果你用这两个工具会更快些： [online Solidity realtime compiler](https://ethereum.github.io/browser-solidity/) 或者 [Mix IDE](https://github.com/ethereum/wiki/wiki/Mix:-The-DApp-IDE)。

```
var primaryAddress = eth.accounts[0]
var abi = [{ constant: false, inputs: { name: 'a', type: 'uint256' } }]
var MyContract = eth.contract(abi)
var contract = MyContract.new(arg1, arg2, ..., {from: primaryAddress, data: evmByteCodeFromPreviousSection})
```

所有二进制数据都以十六进制形式序列化。 十六进制字符串的前缀始终为 `0x`。

请注意，`arg1，arg2，...`是合同构造函数的参数，以防它接受任何参数。 如果契约不需要任何构造函数参数，则可以省略这些参数。

值得指出的是，此步骤需要您支付执行费用, 一旦您的交易成为一个区块，您在帐户上的余额（您在from的字段中作为发件人）将根据HPB EVM的GAS规则减少, 一段时间后，您的交易应该出现在一个块中，确认它所带来的状态是一致的,你的合同现在住在区块链上。

执行相同操作的异步方式如下所示：

```
MyContract.new([arg1, arg2, ...,]{from: primaryAccount, data: evmCode}, function(err, contract) {
  if (!err && contract.address)
    console.log(contract.address);
});
```

## 合约交互

Interaction with a contract is typically done using an abstraction layer such as the [eth.contract()](https://github.com/ethereum/wiki/wiki/JavaScript-API#web3ethcontract)function which returns a javascript object with all of the contract functions available as callable functions in javascript.

The standard way to describe the available functions of a contract is the [ABI definition](https://github.com/ethereum/wiki/wiki/Ethereum-Contract-ABI). This object is an array which describles the call signature and return values for each available contract function.

```
var Multiply7 = eth.contract(contract.info.abiDefinition);
var myMultiply7 = Multiply7.at(address);
```

Now all the function calls specified in the ABI are made available on the contract instance. You can just call those methods on the contract instance in one of two ways.

```
> myMultiply7.multiply.sendTransaction(3, {from: address})
"0x12345"
> myMultiply7.multiply.call(3)
21
```

When called using `sendTransaction` the function call is executed via sending a transaction. This will cost ether to send and the call will be recorded forever on the blockchain. The return value of calls made in this manner is the hash of the transaction.

When called using `call` the function is executed locally in the EVM and the return value of the function is returned with the function. Calls made in this manner are not recorded on the blockchain and thus, cannot modify the internal state of the contract. This manner of call is referred to as a **constant** function call. Calls made in this manner do not cost any ether.

You should use `call` if you are interested only in the return value and use `sendTransaction` if you only care about *side effects* on the state of the contract.

In the example above, there are no side effects, therefore `sendTransaction` only burns gas and increases the entropy of the universe.

## Contract metadata

In the previous sections we explained how you create a contract on the blockchain. Now we will deal with the rest of the compiler output, the **contract metadata** or contract info.

When interacting with a contract you did not create you might want documentation or to look at the source code. Contract authors are encouraged to make such information available by registering it on the blockchain or through a third party service, such as [EtherChain](https://www.etherchain.org/contracts). The `admin` API provides convenience methods to fetch this bundle for any contract that chose to register.

```
// get the contract info for contract address to do manual verification
var info = admin.getContractInfo(address) // lookup, fetch, decode
var source = info.source;
var abiDef = info.abiDefinition
```

The underlying mechanism that makes this work is is that:

- contract info is uploaded somewhere identifiable by a *URI* which is publicly accessible
- anyone can find out what the *URI* is only knowing the contracts address

These requirements are achieved using a 2 step blockchain registry. The first step registers the contract code (hash) with a content hash in a contract called `HashReg`. The second step registers a url with the content hash in the `UrlHint` contract. These [registry contracts](https://github.com/ethereum/go-ethereum/blob/develop/common/registrar/contracts.go) were part of the Frontier release and have carried on into Homestead.

By using this scheme, it is sufficient to know a contract’s address to look up the url and fetch the actual contract metadata info bundle.

So if you are a conscientious contract creator, the steps are the following:

1. Deploy the contract itself to the blockchain
2. Get the contract info json file.
3. Deploy contract info json file to any url of your choice
4. Register codehash ->content hash -> url

The JS API makes this process very easy by providing helpers. Call `admin.register` to extract info from the contract, write out its json serialisation in the given file, calculates the content hash of the file and finally registers this content hash to the contract’s code hash. Once you deployed that file to any url, you can use `admin.registerUrl` to register the url with your content hash on the blockchain as well. (Note that in case a fixed content addressed model is used as document store, the url-hint is no longer necessary.)

```
source = "contract test { function multiply(uint a) returns(uint d) { return a * 7; } }"
// compile with solc
contract = eth.compile.solidity(source).test
// create contract object
var MyContract = eth.contract(contract.info.abiDefinition)
// extracts info from contract, save the json serialisation in the given file,
contenthash = admin.saveInfo(contract.info, "~/dapps/shared/contracts/test/info.json")
// send off the contract to the blockchain
MyContract.new({from: primaryAccount, data: contract.code}, function(error, contract){
  if(!error && contract.address) {
    // calculates the content hash and registers it with the code hash in `HashReg`
    // it uses address to send the transaction.
    // returns the content hash that we use to register a url
    admin.register(primaryAccount, contract.address, contenthash)
    // here you deploy ~/dapps/shared/contracts/test/info.json to a url
    admin.registerUrl(primaryAccount, hash, url)
  }
});
```

## Testing contracts and transactions

Often you need to resort to a low level strategy of testing and debugging contracts and transactions. This section introduces some debug tools and practices you can use. In order to test contracts and transactions without real-word consequences, you best test it on a private blockchain. This can be achieved with configuring an alternative network id (select a unique integer) and/or disable peers. It is recommended practice that for testing you use an alternative data directory and ports so that you never even accidentally clash with your live running node (assuming that runs using the defaults. Starting your `geth` with in VM debug mode with profiling and highest logging verbosity level is recommended:

```
geth --datadir ~/dapps/testing/00/ --port 30310 --rpcport 8110 --networkid 4567890 --nodiscover --maxpeers 0 --vmdebug --verbosity 6 --pprof --pprofport 6110 console 2>> ~/dapp/testint/00/00.log
```

Before you can submit any transactions, you need set up your private test chain. See [Test Networks](http://ethdocs.org/en/latest/network/test-networks.html#test-networks).

```
// create account. will prompt for password
personal.newAccount();
// name your primary account, will often use it
primary = eth.accounts[0];
// check your balance (denominated in ether)
balance = web3.fromWei(eth.getBalance(primary), "ether");
```

```
// assume an existing unlocked primary account
primary = eth.accounts[0];

// mine 10 blocks to generate ether

// starting miner
miner.start(4);
// sleep for 10 blocks (this can take quite some time).
admin.sleepBlocks(10);
// then stop mining (just not to burn heat in vain)
miner.stop();
balance = web3.fromWei(eth.getBalance(primary), "ether");

```

After you create transactions, you can force process them with the following lines:

```
miner.start(1);
admin.sleepBlocks(1);
miner.stop();

```

You can check your pending transactions with:

```
// shows transaction pool
txpool.status
// number of pending txs
eth.getBlockTransactionCount("pending");
// print all pending txs
eth.getBlock("pending", true).transactions

```

If you submitted contract creation transaction, you can check if the desired code actually got inserted in the current blockchain:

```
txhash = eth.sendTansaction({from:primary, data: code})
//... mining
contractaddress = eth.getTransactionReceipt(txhash);
eth.getCode(contractaddress)

```

[Next ](http://ethdocs.org/en/latest/contracts-and-transactions/accessing-contracts-and-transactions.html)[ Previous](http://ethdocs.org/en/latest/contracts-and-transactions/account-types-gas-and-transactions.html)

 