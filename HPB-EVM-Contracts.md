# HPB Contracts

## What’s a contract?

A contract is a combination of code (functionality) and data (status) and is located at a specific address on the Ethereum blockchain. Contract accounts can pass messages among themselves and perform actual Turing-complete calculation. A contract is usually characterized by a blockchain and generated in a binary format specific of Ethereum. It is therefore called the Ethereum Virtual Machine (EVM) bytecodes. Now HPB also uses the same architecture from Ethereum in its upper layers. This article introduces basic concepts of a HPB contract. 

Contracts are often written in high-level programming languages (such as Solidity) and then compiled into bytecodes for uploading into the blockchain.

Other languages are involved as well, especially Serpent and LLL, which are further explained in the [Ethereum's High-Level Languages]() section of this document.

Integrated development environments and developers’ toolkits listed in [Dapp Development Resources]() can help you use these required languages and provide you with features such as testing and deployment.

## EVM High-level language

Earlier versions of contracts existed as blockchains in Ethereum-specific binary format (EVM bytecodes) and were executed by Ethereum Virtual Machine(EVM). However, contracts are now usually written in higher-level languages and then compiled into bytecodes using EVM compilers for deployment to the blockchain.

Below are various high-level languages that developers can use to write smart contracts for Ethereum.

### Solidity

Solidity is a JavaScript-like language that allows you to develop contracts and compile them into EVM bytecodes. It is currently the flagship language for EVM development and the most popular as well.

- [Solidity Documentation][3] - Solidity is the flagship Ehthereum programming language for writing contracts.
- [Solidity online realtime compiler][4]
- [Standardized Contract APIs][5]
- [Useful Ðapp Patterns][6] - Code Snippets useful for Ðapp development.

### Serpent

Serpent is a Python-like language that can be used to develop contracts and compile to EVM bytecodes. It is designed to be as simple as possible, combining efficiency advantages of low-level languages with easy programming styles while adding special domain features to contract programming. Serpent compiles with LLL.

- [Serpent on the ethereum wiki][7]
- [Serpent EVM compiler][8]

### LLL

[Lisp Like Language (LLL)][9] is a low-level language similar to the assembly language. It features great simplicity. Basically, it’s just a small wrapper that directly encodes in EVM. 

- [LIBLLL in GitHub][10]
- [Examples of LLL][11]

### Mutan (deprecated)

[Mutan][12] is a statically type-C language designed and developed by Jeffrey Wilcke, which is no longer in maintenance.

## Let’s develop a contract

No language would be complete without the “Hello World” program. In an Ethereum environment, Solidity has no obvious way to “export” strings. The closest equivalent is to use a log event to put the strings into the blockchain:

```
contract HelloWorld {
        event Print(string out);
        function() { Print("Hello, World!"); }
}
```

This particular contract will create a log entry on the Print-type blockchain with the parameter "Hello, World!" each time it is executed.

You can also refer to the following documents

[Solidity docs][13] provides tons of examples on how to write a contract.

## Compiling a contract

Compilation of reliability contracts can be done through various mechanisms.

- Using the `solc` compiler via the command line.
- Using `web3.eth.compile.solidity` in the javascript console provided by `geth` or `eth` (This still requires the `solc` compiler to be installed).
- The [online Solidity realtime compiler][14].
- The [Meteor dapp Cosmo for building solidity contracts][15].
- The [Mix IDE][16].
- The [Ethereum Wallet][17].

note:

More about the contract compiling codes can be found here [here]().

### Setting solidity compiler in geth

If you start a geth node, you can check which compilers are available.

```
> web3.eth.getCompilers();
["lll", "solidity", "serpent"]
```

With this command, an array of strings will be returned indicating currently available compilers.

note:

This `solc` compiler uses `cpp-ethereum` to compile. Or for another way, see this [build it yourself]().

If your executable  `solc` file is at a non-standard location, you can use  `--solc` to specify a custom path for `solcexecutable`.

```
$ geth --solc /usr/local/bin/solc
```

Or you could set it like this when running via the console:

```
> admin.setSolc("/usr/local/bin/solc")
solc, the solidity compiler commandline interface
Version: 0.2.2-02bb315d/.-Darwin/appleclang/JIT linked to libethereum-1.2.0-8007cef0/.-Darwin/appleclang/JIT
path: /usr/local/bin/solc
```

### Compile a simple contract

Let's compile a simple contract code:

```
> source = "contract test { function multiply(uint a) returns(uint d) { return a * 7; } }"
```

This contract provides a single method of - \> multiplication. Just start with a positive integer `a` and returns with a  `a* 7`, and then you are ready to compile the solidity code in the `geth` JS console using [eth.compile.solidity()]():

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

note:

The compiler can also be obtained via [RPC]() or via [web3.javasdk]() to connect to any browser which connect to geoth via RPC/IPC.

The following example shows how to connect to geth via JSON-RPC, so as to use the compiler.

```
$ geth --datadir ~/eth/ --loglevel 6 --logtostderr=true --rpc --rpcport 8100 --rpccorsdomain '*' --mine console  2>> ~/eth/eth.log
$ curl -X POST --data '{"jsonrpc":"2.0","method":"eth_compileSolidity","params":["contract test { function multiply(uint a) returns(uint d) { return a * 7; } }"],"id":1}' http://127.0.0.1:8100
```

A source compiler’s output provides you with contract objects, each of which represents a contract. The actual return value of `eth.compile.solidity` is the mapping of the contract name to the contract object pair. Since our contract name is `test`, `eth.compile.solidity(source).test` will provide you with a contract object for the test contract with the following fields:

- `code`

Compiled EVM bytecodes

- `info`

Other metadata output from the compiler

- `source`

  Sourcecode

- `language`

  Languages to write the contract (Solidity, Serpent, LLL)

- `languageVersion`

  Contract language versions

- `compilerVersion`

Version of the solidity compiler when compiling the contract

- `abiDefinition`

  The [Application Binary Interface Definition][23]

- `userDoc`

  User Manual  [NatSpec Doc][24] 

- `developerDoc`

  Developers’ Manual [NatSpec Doc][25] .

The structure (code and information) of the compiler output reflects two distinctly different deployment paths. The compiled EVM code create transactions through the contract and gets sent onto the blockchain, and the rest (information) will ideally be deployed on decentralized cloud as publicly verifiable metadata to complement codes on the blockchain.

If your source code contains multiple contracts, the output will contain entries for each contract, and the contract information can be retrieved using the contract name as the attribute name. You can try this by using the latest GlobalRegistrar code:

```
contracts = eth.compile.solidity(globalRegistrarSrc)
```

## Create and deploy an contract

Before starting this section, make sure you have an unlocked account and some funds.

Now you will create the contract on the blockchain as an empty address and use the EVM codes from the previous section as data.

These two tools can help you accelerate the process: [online Solidity realtime compiler]() or [Mix IDE]().

```
var primaryAddress = eth.accounts[0]
var abi = [{ constant: false, inputs: { name: 'a', type: 'uint256' } }]
var MyContract = eth.contract(abi)
var contract = MyContract.new(arg1, arg2, ..., {from: primaryAddress, data: evmByteCodeFromPreviousSection})

```

All binary data will be serialized in the hexadecimal form. The prefix of a hex string is always `0x`.

Please note that `arg1, arg2,...` is a parameter to the contract constructor in case it accepts any. They can be omitted if the contract does not require any constructor arguments.

It's worth pointing out that this step requires some execution fee. Once your transaction becomes a block, your balance on the account (you as the sender in the “from” field) will be reduced based on HPS EVM's GAS rules. After some time, your transaction should appear in a block, confirming that the status it brings is consistent, and that your contract now lives on the blockchain.

An asynchronous way to perform the same operation is as follows:

```
MyContract.new([arg1, arg2, ...,]{from: primaryAccount, data: evmCode}, function(err, contract) {
  if (!err && contract.address)
    console.log(contract.address);
});

```

## Contract interaction

Interaction with a contract is typically done using an abstraction layer such as the [eth.contract()][29]function which returns a javascript object with all of the contract functions available as callable functions in javascript.

The standard way to describe the available functions of a contract is the [ABI definition][30]. This object is an array which describles the call signature and return values for each available contract function.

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

You should use `call` if you are interested only in the return value and use `sendTransaction` if you only care about \*side effects\* on the state of the contract.

In the example above, there are no side effects, therefore `sendTransaction` only burns gas and increases the entropy of the universe.

## Contract metadata

In the previous sections we explained how you create a contract on the blockchain. Now we will deal with the rest of the compiler output, the **contract metadata** or contract info.

When interacting with a contract you did not create you might want documentation or to look at the source code. Contract authors are encouraged to make such information available by registering it on the blockchain or through a third party service, such as [EtherChain][31]. The `admin` API provides convenience methods to fetch this bundle for any contract that chose to register.

```
// get the contract info for contract address to do manual verification
var info = admin.getContractInfo(address) // lookup, fetch, decode
var source = info.source;
var abiDef = info.abiDefinition

```

The underlying mechanism that makes this work is is that:

- contract info is uploaded somewhere identifiable by a *URI* which is publicly accessible
- anyone can find out what the *URI* is only knowing the contracts address

These requirements are achieved using a 2 step blockchain registry. The first step registers the contract code (hash) with a content hash in a contract called `HashReg`. The second step registers a url with the content hash in the `UrlHint` contract. These [registry contracts][32] were part of the Frontier release and have carried on into Homestead.

By using this scheme, it is sufficient to know a contract’s address to look up the url and fetch the actual contract metadata info bundle.

So if you are a conscientious contract creator, the steps are the following:

1. Deploy the contract itself to the blockchain
2. Get the contract info json file.
3. Deploy contract info json file to any url of your choice
4. Register codehash -\>content hash -\> url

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

Before you can submit any transactions, you need set up your private test chain. See [Test Networks][33].

```
// create account. will prompt for password
personal.newAccount();
// name your primary account, will often use it
primary = eth.accounts[0];
// check your balance (denominated in ether)
balance = web3.fromWei(eth.getBalance(primary), "ether");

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

[Next ][34][ Previous][35]

[3]: http://solidity.readthedocs.org/en/latest/
[4]: http://ethereum.github.io/browser-solidity/
[5]: https://github.com/ethereum/wiki/wiki/Standardized_Contract_APIs
[6]: https://github.com/ethereum/wiki/wiki/Useful-%C3%90app-Patterns
[7]: https://github.com/ethereum/wiki/wiki/Serpent
[8]: https://github.com/ethereum/serpent
[9]: https://github.com/ethereum/libethereum/tree/develop/liblll
[10]: https://github.com/ethereum/libethereum/tree/develop/liblll
[11]: https://www.reddit.com/r/ethereum/comments/3secu1/anyone_have_a_copy_of_the_old_lll_tutorials/
[12]: https://github.com/obscuren/mutan
[13]: https://solidity.readthedocs.org/en/latest/
[14]: https://ethereum.github.io/browser-solidity/
[15]: https://github.com/SilentCicero/meteor-dapp-cosmo
[16]: https://github.com/ethereum/wiki/wiki/Mix:-The-DApp-IDE
[17]: https://github.com/ethereum/mist/releases
[23]: https://github.com/ethereum/wiki/wiki/Ethereum-Contract-ABI
[24]: https://github.com/ethereum/wiki/wiki/Ethereum-Natural-Specification-Format
[25]: https://github.com/ethereum/wiki/wiki/Ethereum-Natural-Specification-Format
[29]: https://github.com/ethereum/wiki/wiki/JavaScript-API#web3ethcontract
[30]: https://github.com/ethereum/wiki/wiki/Ethereum-Contract-ABI
[31]: https://www.etherchain.org/contracts
[32]: https://github.com/ethereum/go-ethereum/blob/develop/common/registrar/contracts.go
[33]: http://ethdocs.org/en/latest/network/test-networks.html#test-networks
[34]: http://ethdocs.org/en/latest/contracts-and-transactions/accessing-contracts-and-transactions.html
[35]: http://ethdocs.org/en/latest/contracts-and-transactions/account-types-gas-and-transactions.html

