# NEO Smart Contract Tutorial

Status: Work in progress

## How to write Neo Smart Contracts - A complete step-by-step guide

### Goals, purpose, assumptions..
This tutorial is a step-by-step guide to start writing Smart Contracts for the NEO Blockchain.  Getting the own code running on a Blockchain can be a brain-stretching and complex task. This tutorial should give you an easy-to-follow documentation to start developing NEO Smart Contracts as fast as possible. I will explain every facet of the process, 
to ease the entry barrier. My goal is to put together a complete guide. Let me know if i left something out so that i can fill the gap. 

For this tutorial, i wrote two Smart Contracts that will help me explain the technical aspects as the design aspects, that you should consider. 
The NeoSmartAddress contract, that i provide here to explain all steps, is simple but powerful. Every owner of a Neo-Wallet can invoke the NeoSmartAddress contract to create a desired alias for his public-key / wallet address. From that time on every dApp or exchange that supports the NeoSmartAddress can accept the user-chosen addresses. Precisely that means: everyone that invokes the NeoSmartAddress contract by passing the "read" operation and the given alias can get the according public address back. 

This has a lot of advantages over the actual public key: 
* NEO user doesn't need to copy-paste public keys from somewhere anymore
* This Smart-Contract functions as a key store for the user 
* Sharing of a Neo-Address becomes easier
* Memorizing the public address becomes possible      

### NEO Blockchain - NEO and GAS
NEO is the governing Coin of the NEO Smart Economy. For staking NEO in a personal Wallet you will receive GAS as a reward. GAS is the Token that powers the NEO Blockchain, the Utility-Token. Users of the Blockchain pay fees in GAS to deploy and run NEO Smart Contracts, since the computing resources consumed by the contract need to be paid. GAS is generated at a rate of 8 GAS per Block of the NEO Blockchain and is equally distributed to the NEO holders. The rate of production is reduced by 1 token for every 2 million blocks generated. Currently about two Blocks in a minute are generated.
If you launch your own ICO on the NEO Blockchain, then your Token is called NEP-5 (NEO Enhancement Proposal) Token.

### Developing Stages



### INSTALLATION 
Install Docker
Install NEO GUI
Install NEO CLI

### GETTING THINGS RUNNING
Docker-compose up NEO 
Linking everything together
Generating a Wallet

### WRITING & DESIGNING 
What is a Smart Contract
Designing a Smart Contract
Writing a Smart Contract

### RUNNING YOUR CODE

Building your SmartContract


Deploying a Smart Contract
Testinvoking a Smart Contract



If you like to dive deeper, there are a lot of documentations that you can find on every step that I will mention.

