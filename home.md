# Home Page os GeniusTokens Project

## This is the general flow of the Genius Tokens system

![Process-Flow](uploads/a3969407e4c549106f25c76caaaac55d/Process-Flow.jpg)

## These are the components of the System

![Patent-Figure-1-Architecture](uploads/29c36f7d7ac0d0bc7332d9980dcf3a71/Patent-Figure-1-Architecture.jpg)

- Generic BlockChain CryptoToken = Ethereum based smart contract using an Escrow like system that feeds the “Real” POW hash codes to Smart Contract to check consensus. [Repo](https://gitlab.geniusventures.io:8486/GeniusVentures/pay-channel-eth/-/wikis/Genius-Tokens-Smart-Contract-Repo)
- Communication Component = ipfs pub/sub using Gossip protocol. [Repo](https://gitlab.geniusventures.io:8486/GeniusVentures/ipfs-pubsub/-/wikis/IPFS-Pub-Sub-Gossip-CPP)
- Proof of Work Component = partially built, but gathers all “real” POW from all nodes and passes them to the smart contract for consensus check
- Directed Acyclic CryptoToken = Partially built DAG system built off of Nano, still need to add POW interface
- Distributed File System = ipfs-lite (already built) [Repo](https://gitlab.geniusventures.io:8486/GeniusVentures/ipfs-lite-cpp/-/wikis/IPFS-Lite-in-CPP)
- Delivery/Storage Component – LevelDB with ipfs backing, CRDT library needs to be integrated as full DAG is stored on ifps and branch roots and sub-branches need to be synchronized
  - https://arxiv.org/abs/2004.00107 paper on similar system
  - CRDT cpp library is available, ipfs-lite, levelDB, ifps pub/sub gossip are already integrated.
- CryptoToken Wallet = Flutter/Parabeac design and Dart code in development, Wallet is actually Wallet for two Crypto’s Genius Token (GNUS) and SuperGenius Token (SGNUS) and DApp combined
- Processing Component = Work to be done by for integration with Games/App Shader/OpenCL processing
- Software Development Kit API = work to be done for interface to Processing Component and checking wallet balance for In-App Purchases
