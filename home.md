# Home Page of GeniusTokens Project

The code is based off the follow patent

[Distibuted General Purpose Computing System with CryptoToken Payment System](uploads/070cfcb3a4bba6ee503a78b658ca6895/Distibuted_General-Purpose_Computing_System_with_Cryptotoken_Payment_System-patent-pending.pdf)

## This is the general flow of the Genius Tokens system

![Genius CryptoToken Process-Flow](uploads/7c06901ccb98bef634ac2032ff38db7f/Process-Flow-print.jpg)

## These are the components of the System

![Patent-Figure-1-Architecture](uploads/29c36f7d7ac0d0bc7332d9980dcf3a71/Patent-Figure-1-Architecture.jpg)

- Generic BlockChain CryptoToken = Ethereum based smart contract using an Escrow like system that feeds the “Real” POW hash codes to Smart Contract to check consensus. [Wiki/Repo](https://gitlab.geniusventures.io:8486/GeniusVentures/pay-channel-eth/-/wikis/Genius-Tokens-Smart-Contract-Repo)
- Communication Component = ipfs pub/sub using Gossip protocol. [Wiki/Repo](https://gitlab.geniusventures.io:8486/GeniusVentures/ipfs-pubsub/-/wikis/IPFS-Pub-Sub-Gossip-CPP)
- Proof of Work Component = partially built, but gathers all “real” POW from all nodes and passes them to the smart contract for consensus check
- Directed Acyclic CryptoToken = Partially built DAG system built off of Nano, still need to add POW interface. [Wiki/Repo](https://gitlab.geniusventures.io:8486/GeniusVentures/supergenius/-/wikis/SuperGenius-Token-Fast-DAG-based-blockchain)
- Distributed File System = ipfs-lite (already built) [Wiki/Repo](https://gitlab.geniusventures.io:8486/GeniusVentures/ipfs-lite-cpp/-/wikis/IPFS-Lite-in-CPP)
- Delivery/Storage Component – LevelDB with ipfs backing, CRDT library needs to be integrated as full DAG is stored on ifps and branch roots and sub-branches need to be synchronized
  - https://arxiv.org/abs/2004.00107 paper on similar system
  - CRDT cpp library is available. [Repo](https://github.com/CBaquero/delta-enabled-crdts), [ipfs-lite](https://gitlab.geniusventures.io:8486/GeniusVentures/ipfs-lite-cpp), [levelDB](https://github.com/google/leveldb), [ifps pub/sub gossip](https://gitlab.geniusventures.io:8486/GeniusVentures/ipfs-pubsub/-/tree/cross-build) are already integrated.
- CryptoToken Wallet = Flutter/Parabeac design and Dart code in development, Wallet is actually Wallet for two Crypto’s Genius Token (GNUS) and SuperGenius Token (SGNUS) and DApp combined. [Wiki/Repo](https://gitlab.geniusventures.io:8486/GeniusVentures/GeniusWallet/-/wikis/Genius-Wallet)
- Processing Component = Work to be done by for integration with Games/App Shader/OpenCL processing will be part of SDK. [Wiki/Repo](https://gitlab.geniusventures.io:8486/GeniusVentures/supergenius/-/wikis/home#supergenius-processing-component-information)
- Software Development Kit API = work to be done for interface to Processing Component and checking wallet balance for In-App Purchases. [Wiki/Repo](https://gitlab.geniusventures.io:8486/GeniusVentures/GeniusSDK/-/wikis/Genius-SDK-Home-Page)
- (Not Shown) Third Party support library, includes cross Platform libraries for Boost, GSL, GTest, Curl, Cryptopp, 25519, flutter, Parabeac, gnostic, grpc, hat-trie, ipfs-lite-cpp, openssl, json, leveldb, libp2p, lmdb rapidjson, restclient-cpp, spdlog [Repo](https://gitlab.geniusventures.io:8486/GeniusVentures/thirdparty)

### Please adhere to the coding standards documentation

[Coding Standards.md](https://gitlab.geniusventures.io:8486/GeniusVentures/geniustokens/-/blob/master/Coding%20Standards.md)

### Preferred contributor guidelines

- Use the develop branch unless you are working on a major change that you think will be hard to fix breaking the develop branch, or is a major feature then use a feature branch and do a pull request to the develop branch. 
- Use git rebase instead of merge [Here's Why](https://spin.atomicobject.com/2017/04/23/maintain-clean-git-history/)
- Pulls to master will be done on an as needed bases, since we are in MVP, this won't be very often.

### Also please read this blog about the appropriate way to use git rebase workflows.

[Git Rebase Workflow](https://nvie.com/posts/a-successful-git-branching-model/)

### Related pages
[Internal Processing With BlockChain](https://gitlab.geniusventures.io:8486/GeniusVentures/geniustokens/-/wikis/Internal-Processing-With-BlockChain)
