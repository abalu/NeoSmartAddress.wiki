# NEO Smart Contract Tutorial

Status: Work in progress

## How to write Neo Smart Contracts – A beginner’s guide.

### INTRO: Goals, purpose, assumptions..
This tutorial is a step-by-step guide to start writing Smart Contracts on the NEO Blockchain.  Getting the own code running on a Blockchain can be a brain-streching and complex task. 
This page should give you an easy-to-follow documentation to start developing NEO SmartContracts as fast as possible. I will explain ever facet of the process. My goal is to put together a complete guide. Let me know if you stuck somewhere or if parts are missing. I will try to improve them.

The NeoSmartAddress contract, that i provide here to explain all steps, is simple but powerful. Every owner of a Neo-Wallet can invoke the NeoSmartAddress contract to create a desired alias for his public-key / wallet address. From that time on every dApp or exchange that supports the NeoSmartAddress can accept the user-chosen addresses. Precisely that means: everyone that invokes the NeoSmartAddress contract by passing the "read" operation and the given alias can get the according public address back. 

This has a lot of advantages over the actual public key: 
* NEO user doesn't need to copy-paste public keys from somewhere anymore
* This Smart-Contract functions as a key store for the user 
* Sharing of a Neo-Address becomes easier
* Memorizing the public address becomes possible      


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

