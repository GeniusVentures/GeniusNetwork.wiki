# Description

Pub/Sub in general uses ifps-pubsub library which is using the libp2p [gossip protocol](https://docs.libp2p.io/concepts/publish-subscribe/) 

All communications should be defined in OpenAPI yaml files under the project gRPCForSuperGenius.

The readme for how to generate C++ code is in the [README.md](../gRPCForSuperGenius/-/blob/master/README.md) in that project)

# Processing pub/sub

After a processing block is in the database, the processing nodes (clients device), syncs to the database using CRDT system.  Once they find a node to be processed they use pub/sub to Join or Create pub/sub room for processing a set of blocks.






