

  Solidity是一种智能合约高级语言，运行在HPB的主链之上--即虚拟机（EVM）.这种语言首先大范围的使用是在Etherum主链上，现在几乎大部分区块链项目都支持Solidity语言，同样HPB可以完美支持此高级语言。

### 语言特性

Solidity的语法接近于Javascript，是一种面向对象的语言。但作为一种真正意义上运行在网络上的去中心合约，它又有很多的不同，下面列举一些：

- 以太坊底层是基于帐户，而非UTXO的，所以有一个特殊的`Address`的类型。用于定位用户，定位合约，定位合约的代码（合约本身也是一个帐户）。
- 由于语言内嵌框架是支持支付的，所以提供了一些关键字，如`payable`，可以在语言层面直接支持支付。
- 存储是使用网络上的区块链，数据的每一个状态都可以永久存储，所以需要确定变量使用内存，还是区块链。
- 运行环境是在去中心化的网络上，会比较强调合约或函数执行的调用的方式。因为原来一个简单的函数调用变为了一个网络上的节点中的代码执行。
- 最后一个非常大的不同则是它的异常机制，一旦出现异常，所有的执行都将会被回撤，这主要是为了保证合约执行的原子性，以避免中间状态出现的数据不一致。

### 例子

下面是Solidity语言编写的简单合约HelloWorld的例子：

```
pragma solidity ^0.4.0;

contract HelloWorld{
    uint balance;
    function update(uint amount) returns (address, uint){
        balance += amount;
        return (msg.sender, balance);
    }
}

```

 如果你想更多的了解Solidity语言的细节，请参考期[英文官网](https://solidity.readthedocs.io/en/latest/)，或者其[中文官网](https://solidity-cn.readthedocs.io/zh/develop/)。

 

 

 

 