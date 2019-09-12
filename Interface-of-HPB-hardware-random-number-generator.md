## 1.   Introduction

There are two types of interfaces through which the random number generator can be called.

1. Get the random number through RPC (Remote Procedure Call)
2. Get the random number through smart contract

 

## 2.   Interface definitions

### 2.1 Get the random number through RPC (Remote Procedure Call)

Interface name: hpb_getRandom

Parameters: block number, Integer or “latest”

Return value: random number 

#### 2.1.1 Using parameter “latest” to get the random number

Example:

`curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"hpb_getRandom","params": ["latest"],"id":1}' http://pub.node.hpb.io`

Return value:

`{"jsonrpc":"2.0","id":1,"result":"0x45e5b62b748859b8eaf245406f5734244c5fef80d65f973b0a96407cf733db51"}`

 

#### 2.1.2 Get the random number in a specific block

example: 

`curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"hpb_getRandom","params":  ["0x3f21"],"id":1}' http://pub.node.hpb.io`

return value

`{"jsonrpc":"2.0","id":1,"result":"0x45e5b62b748859b8eaf245406f5734244c5fef80d65f973b0a96407cf733db51"}`

 

### 2.2 Get the random number through smart contract

Users can get the random number in a smart contract by calling block.random

The smart contract MUST be compiled by HPB official compiler.



Contract example:

\```

`pragma solidity ^0.5.1;`

`contract MYTEST{`

`​    bytes32 random;`

`​    function getrandom()public {`

`​           random = block.random;`

`​    }`

`​    function print() view public returns(bytes32){`

`​        return random;`

`​    }`

`}`

\```

How to run the example:

1. Deploy the smart contract on HPB MainNet using a tool such as https://remix.hpb.io/ after installing the HPB Chrome Extension.
2. Execute getrandom() function
3. Display the random number by calling print() function
4. Call print() function