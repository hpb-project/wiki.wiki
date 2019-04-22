## An Introduction to EVM Virtual Machines

The virtual machine used in HPB is the same as that in ETH, therefore one needs to first and foremost understand the concept of the virtual machine before he/she sets out to develop the HPB contract. A virtual machine is a complete computer system that is software-simulated, that has full hardware system functionalities and that runs in an isolated environment. Examples of a virtual machine would be virtualized physical machine VMware, Java virtual machines, etc. EVM (Ethereum Virtual Machine) is a code-running environment built on Ethereum blockchain, whose main role is to handle smart contracts within the Ethereum system. 

Simply put, an EVM is a completely separate sandbox, which holds and runs the contract code completely inside itself. Since EVMs are scattered across computers of each node, companies that wish to create smart contracts can create applications that run on them using programming languages such as JavaScript and Python. In the meanwhile, the EVM can be isolated from the rest of the main network, not affecting its operation. For this reason, Ethereum is sometimes dubbed the “world-wide computer”. 

In order to reduce consumption of resource and ensure performance, EVM does not use a model that simulates a complete computer, but rather uses a more lightweight version that only simulates the institutional frame of the computer. According to its developing team, their goal is to build systems that are simple to use, deterministic, easy to optimize, space-saving, secure, and specially dedicated to blockchain development. In addition, at the Devcon3 conference in 2017, Ethereum developers also launched Solidity, a high-level programming language based on Ethereum's electronic distributed coding contract, in the hope of further expanding the scope of application of their technology.

Theoretically speaking, Ethereum is Turing-complete, and its virtual machine provides the basis for the realization of intelligent contracts, which can achieve operations of any level of complexity. However, it’s not free of defects. 

For more, please read the following: [EVM Tutorials][1]。

This article[click here][2] introduces how to understand EVM, its relation with Solidity from another perspective and instructs you to make use of the Debug tools. 

[1]: https://github.com/ethereum/wiki/wiki/Ethereum-Virtual-Machine-(EVM)-Awesome-List
[2]: https://github.com/CoinCulture/evm-tools/blob/master/analysis/guide.md

