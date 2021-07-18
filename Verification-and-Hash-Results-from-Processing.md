# Jobs/Macro Jobs/Micro Jobs, oh my!

A job is a set of data that will be processed using AI/ML learning/inference models and the results stored back into a stream (IPFS, websockets, FTP, etc).  Currently, we will only support IFPS.

A slicer slices the Job into Macro Jobs, Micro jobs using block size that as predefined default values.

The slicing code will produce N+1 Microjobs.  The +1 is the verification data in which the slicer selects 1 block from each of the other microjob blocks randomly and places them into the N+1 microjob.  Nodes will not know if they are verifying or processing data.

The N+1 blocks use the same GPU code so will generate a hash for a block.  The micro job saves hashes, not a single hash of the microjob, it saves a hash per block of the microjob.

The slicer will have predefine defines for the size of blocks in the code which can be overridden/changed in the dapp.
For instance.

This is an example of the default values that can be used to slice the AI/ML data to be processed

```
#define MICROJOB_BLOCK_WIDTH = 256;
#define MCROJOB_BLOCK_HEIGHT = 256;
#define MICROJOB_X_BLOCK_COUNT = 4;
#define MICROJOB_Y_BLOCK_COUNT = 4;

#define MICROJOB_BLOCK_SIZE = (MICROJOB_BLOCK_WIDTH*MCROJOB_BLOCK_HEIGHT * sizeof(FLOAT32))
#define MICROJOB_SIZE = (MICROJOB_X_BLOCK_COUNT * MCROJOB__Y_BLOCK_COUNT) * MICROJOB_BLOCK_SIZE
```

This would make 1024x1024 * 32-bit float data (4 MegaBytes of data) to process for a microjob.

A macro job could have 10 of these for 40 Megabytes of data.

A Job could have 5 of these for 200 Megabytes of data

The number of hashes generated would be 16 (MICROJOB_X_BLOCK_COUNT * MICROJOB_Y_BLOCK_COUNT) for each microjob.  These values are store with the processed data in the data storage (currently only IPFS).