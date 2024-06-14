<div align="justify">
Ethereum has been known for its versatility and extensive range of applications since its inception. With the rise in popularity and transaction surge, Ethereum has to adapt to the increased transaction volume and scale further. Scalability is looked forward to as a significant opportunity for Ethereum, and to seize this, Ethereum proposed several upgrades, including the transition from Proof of Work (PoW) to Proof of Stake (PoS), shard chains and more. These advancements are poised to increase the network's capacity and efficiency, making it more scalable and capable of handling more transactions without compromising security or decentralisation.

## Enter ''The Merge''
Before The Merge, Ethereum's block times were around 15-20 seconds, serving an average of [10–12 transactions per second (tps](https://etherscan.io/)). The Merge was a highly anticipated and significant upgrade for Ethereum Blockchain. The most notable change brought by The Merge was a dramatic reduction in energy consumption by transitioning from Proof-of-Work to Proof-of-Stake. Estimates suggest that Ethereum's energy usage dropped by over[ 99.95%](https://ethereum.org/en/roadmap/merge/) and fixed the block time to 12 seconds, hence, improving the tps. This transition required a significant change in the Ethereum client structure. Ethereum node now consists of two components: execution client- which manages the EVM operations, and consensus client- which manages the proof of stake consensus.  

## What plans after Merge?
As a conscious step towards improving the network architecture, Ethereum proposed the concept of sharding in the network. The original idea of sharding involves creating multiple parallel chains, called shards, that run alongside the main chain. Each shard handles a portion of the transactions on the Ethereum blockchain with its own group of validators. With the workload division among shards, each node has less to do, speeding up the overall process in the network. However, implementing sharding is complex and takes a significant amount of time.

While research on sharding was advancing, smart contract developers were searching for a quick fix, which resulted in the evolution of Layer 2 solutions, fondly called the L2. The L2, like Rollups, took the scalability opportunity further. Rollups moved the transaction processing off-chain while maintaining the security and decentralisation of the Ethereum main chain. Rollups bundle multiple transactions into a single batch, which is then committed to the Ethereum main chain, exponentially reducing the on-chain load and increasing throughput.


## Rollups- The Road To Scalability

Rollups are special applications that run on top of Ethereum. They come with a separate chain, with their own network of nodes and a consensus mechanism. The rollup chain executes the Ethereum transactions on its chain, “rolls” them up into one batch, and stores the results in the blockchain.

In order to ensure the validity of transactions processed off the Ethereum main chain, rollups use cryptographic proofs. Based on the nature of cryptographic proofs, the rollups are classified like Zero-Knowledge Rollups, Optimistic Rollups, etc. Zero-Knowledge Rollups (zk-rollups) use proofs that show the transactions are valid without revealing the details, and Optimistic Rollups assume transactions are valid unless challenged with fraud proofs if someone suspects an error. 

The rollup manages the expensive and computationally-intensive data processing while using Ethereum to store only the relevant proofs. It also avails calldata, the least expensive data location in smart contracts, where the function arguments are stored. The users can thus perform transactions at a lower cost. 

Around 97% of the fees on a rollup are related to calldata of Ethereum. These costs stem from the Ethereum node's necessity to process data, which remains on the chain forever. However, rollups do not need to keep this data on-chain for extended periods. After providing sufficient time to verify the rollup transaction, rollup operators or other users can store the data off-chain.

Rollups will become more affordable if the cost of data storage on Ethereum decreases. Sharding can decrease the cost of data storage, but its implementation might be long. Rollups could deliver quick benefits and improve further once sharding is implemented. The Ethereum upgrade plans were, therefore, revised to focus on rollup-centric designs. Consequently, the sharding plans were also updated to Danksharding.


## Danksharding: A Revolutionary Update of Ethereum
The Danksharding refers to an updated sharding design. Danksharding supports rollups by providing a separate cheaper space for storing its data. The current sharding design, EIP-4844, known as Proto-Danksharding, is an intermediary version of Danksharding, deriving its name from Ethereum researchers Protolambda and Dankrad Fiest.

### EIP-4844: Shard Blob Transactions

EIP-4844 introduces a new kind of transaction type that accepts “blobs” of data to be stored in the consensus client for a short time.

Blob stands for “binary large objects”, which refer to dynamic memory spaces. A blob can store 4096 elements of 32 bytes each, with a long-term maximum of 16 blobs per block, thereby allowing 4096 * 32 bytes * 16 per block = 2 MiB per block maximum [2]. The maximum number of blobs allowed per block can initially be low and increase in future network upgrades [2].

<div align="center">
<img src="https://github.com/ananthanir/4844/assets/25743008/21c39d19-9d1a-497e-876a-2b8e6f4c1950" alt="Cartoon ProtoDanksharding" width="50%" height="50%">
</div>

Proto-Danksharding says that the rollup data can be stored in blobs, and these blobs can be stored in the consensus client (beacon node).  According to Proto-Danksharding, rollup data can be stored in blobs within the beacon nodes. Despite their potential size, these blobs are relatively inexpensive to transact because they are managed by the consensus layer rather than Ethereum's computationally expensive execution layer.


The rollup requires the data stored in the blob to verify transaction execution. However, this data does not need to be available indefinitely and will be automatically deleted after a period (currently 2 weeks). Additionally, the blob data isn't accessible by the EVM, which reduces costs.

<div align="center">
<img src="https://github.com/ananthanir/4844/assets/25743008/f4b694cd-5ddc-41d6-aee5-1a1c53bace86" alt="Cartoon ProtoDanksharding" width="80%" height="80%">
</div>


</div>