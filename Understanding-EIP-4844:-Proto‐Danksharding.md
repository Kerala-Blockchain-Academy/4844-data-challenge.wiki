<div align="justify">
Ethereum has been known for its versatility and extensive range of applications since its inception. With the rise in popularity and transaction surge, Ethereum has to adapt to the increased transaction volume and scale further. Scalability is looked forward to as a significant opportunity for Ethereum, and to seize this, Ethereum proposed several upgrades, including the transition from Proof of Work (PoW) to Proof of Stake (PoS), shard chains and more. These advancements are poised to increase the network's capacity and efficiency, making it more scalable and capable of handling more transactions without compromising security or decentralisation.

## Enter [The Merge](https://medium.com/blockchain-stories/the-merge-whats-next-for-ethereum-eth-in-2023-350c07f5d0e3)
Before The Merge, Ethereum's block times were around 15-20 seconds, serving an average of [10–12 transactions per second (tps](https://etherscan.io/)). The Merge was a highly anticipated and significant upgrade for Ethereum Blockchain. The most notable change brought by The Merge was a dramatic reduction in energy consumption by [transitioning from Proof-of-Work to Proof-of-Stake](https://medium.com/blockchain-stories/ethereum-2-0-the-beacon-chain-d669fa65e50d). Estimates suggest that Ethereum's energy usage dropped by over[ 99.95%](https://ethereum.org/en/roadmap/merge/) and fixed the block time to 12 seconds, hence, improving the tps. This transition required a significant change in the Ethereum client structure. Ethereum node now consists of two components: execution client- which manages the EVM operations, and consensus client- which manages the proof of stake consensus.  

## What plans after [Merge](https://medium.com/blockchain-stories/insight-to-ethereum-post-merge-upgrades-64a33f473187)?
As a conscious step towards improving the network architecture, Ethereum proposed the concept of sharding in the network. The original idea of sharding involves creating multiple parallel chains, called shards, that run alongside the main chain. Each shard handles a portion of the transactions on the Ethereum blockchain with its own group of validators. With the workload division among shards, each node has less to do, speeding up the overall process in the network. However, implementing sharding is complex and takes a significant amount of time.

While research on sharding was advancing, [smart contract developers](https://github.com/Kerala-Blockchain-Academy/ethereum-developer-program/wiki) were searching for a quick fix, which resulted in the evolution of Layer 2 solutions, fondly called the L2. The L2, like Rollups, took the scalability opportunity further. Rollups moved the transaction processing off-chain while maintaining the security and decentralisation of the Ethereum main chain. Rollups bundle multiple transactions into a single batch, which is then committed to the Ethereum main chain, exponentially reducing the on-chain load and increasing throughput.


## Rollups - The Road To Scalability

[Rollups](https://kbaiiitmk.medium.com/scaling-the-ethereum-using-rollups-layer-2-a9b488ca2fe) are special applications that run on top of Ethereum. They come with a separate chain, with their own network of nodes and a consensus mechanism. The rollup chain executes the Ethereum transactions on its chain, “rolls” them up into one batch, and stores the results in the blockchain.

In order to ensure the validity of transactions processed off the Ethereum main chain, rollups use cryptographic proofs. Based on the nature of cryptographic proofs, the rollups are classified like Zero-Knowledge Rollups, Optimistic Rollups, etc. Zero-Knowledge Rollups (zk-rollups) use proofs that show the transactions are valid without revealing the details, and Optimistic Rollups assume transactions are valid unless challenged with fraud proofs if someone suspects an error. 

The rollup manages the expensive and computationally-intensive data processing while using Ethereum to store only the relevant proofs. It also avails calldata, the least expensive data location in [smart contracts](https://medium.com/blockchain-stories/the-story-of-an-ethereum-smart-contract-e0df5c526724), where the function arguments are stored. The users can thus perform transactions at a lower cost. 

Around 97% of the fees on a rollup are related to calldata of Ethereum. These costs stem from the Ethereum node's necessity to process data, which remains on the chain forever. However, rollups do not need to keep this data on-chain for extended periods. After providing sufficient time to verify the rollup transaction, rollup operators or other users can store the data off-chain.

Rollups will become more affordable if the cost of data storage on Ethereum decreases. Sharding can decrease the cost of data storage, but its implementation might be long. Rollups could deliver quick benefits and improve further once sharding is implemented. The Ethereum upgrade plans were, therefore, revised to focus on rollup-centric designs. Consequently, the sharding plans were also updated to Danksharding.


## Danksharding: A Revolutionary Update of Ethereum

The [Danksharding](https://medium.com/@kbaiiitmk/danksharding-the-next-leap-in-ethereums-scalability-journey-bdd147647c1f) refers to an updated sharding design. Danksharding supports rollups by providing a separate cheaper space for storing its data. The current sharding design, EIP-4844, known as Proto-Danksharding, is an intermediary version of Danksharding, deriving its name from Ethereum researchers Protolambda and Dankrad Fiest.

### EIP-4844: Shard Blob Transactions

EIP-4844 introduces a new kind of transaction type that accepts “blobs” of data to be stored in the consensus client for a short time.

Blob stands for “binary large objects”, which refer to dynamic memory spaces. A blob can store 4096 elements of 32 bytes each, with a long-term maximum of 16 blobs per block, thereby allowing 4096 * 32 bytes * 16 per block = 2 MiB per block maximum [ref](https://www.eip4844.com/). The maximum number of blobs allowed per block can initially be low and increase in future network upgrades [ref](https://www.eip4844.com/).

<div align="center">
<img src="https://github.com/Kerala-Blockchain-Academy/4844-data-challenge/assets/25743008/e82e2f11-ae17-41f0-9e18-56d66aef98ad" alt="Cartoon ProtoDanksharding" width="50%" height="50%">
</div>

Proto-Danksharding says that the rollup data can be stored in blobs, and these blobs can be stored in the consensus client (beacon node).  According to Proto-Danksharding, rollup data can be stored in blobs within the beacon nodes. Despite their potential size, these blobs are relatively inexpensive to transact because they are managed by the consensus layer rather than Ethereum's computationally expensive execution layer.


The rollup requires the data stored in the blob to verify transaction execution. However, this data does not need to be available indefinitely and will be automatically deleted after a period (currently 2 weeks). Additionally, the blob data isn't accessible by the EVM, which reduces costs.

<div align="center">
<img src="https://github.com/Kerala-Blockchain-Academy/4844-data-challenge/assets/25743008/59376767-fdc7-4e37-890e-57142e86f562" width="80%" height="80%">
</div>

Did you know the blob storage cost is measured using a separate metering mechanism? This is called data gas; where 1 byte = 1 data gas that will be priced using a specific pricing logic. This price is lower compared to the normal [gas](https://medium.com/@kbaiiitmk/how-the-gas-fuels-ethereum-blockchain-84dce1f0c7c7) price reducing the transaction cost. The rollups are expected to post a commitment to their transaction data on-chain and the data itself within the blobs. The commitment will be accessible to EVM and persist, whereas the transaction data in the blobs will be periodically pruned. If blob data is to be stored forever, it will shoot up the storage requirements of the consensus client. Since the blob data is non-persistant, the storage cost is also lower.

## How can the Blobs be Verified?

Let’s see with an example. Imagine you have a set of data items to be stored. Since permanent storage of the entire data is costly, you need to find a minimal representation of this data, such that the original data can be recovered or verified using this minimal set. Let’s see how.

Assume you have 100 items, <D0, D1, D2, …D100>. There is a specific data representation method by which this data can be plotted in a graph and represented by the curve below.

<div align="center">
<img src="https://github.com/ananthanir/4844-data-challenge/assets/25743008/1f68cf96-f4c4-4dc2-af3b-d66a84807d66" alt="Cartoon ProtoDanksharding" width="40%" height="40%">
</div>

The commitment for this data will be a set of secret data points; The commitment generation logic will generate these secret data points. Let’s assume 4 data points <D12, D20, D78, D99>, which evaluates to the highlighted positions <P0, P1, P2, P3> in the curve. This commitment will be stored on the chain and the data points will be stored in the blobs.
<div align="center">
<img src="https://github.com/ananthanir/4844-data-challenge/assets/25743008/2e2f6f9a-0096-49dc-8855-357011b35736" width="40%" height="40%">
</div>

To verify the blob data, a prover tries to fit the curve over the blob data and will re-calculate the position of the data points in the commitment. If any blob data has been changed, the curve will be different, and consequently, the commitment data points may not fit in the altered graph.

<div align="center">
<img src="https://github.com/ananthanir/4844-data-challenge/assets/25743008/9ab57e9d-b549-44bd-81be-d042365880be" width="40%" height="40%">
</div>

Thus blob data can be verified using the persistent data available on the chain,
The illustration corresponds to a simplified explanation for a beginner-level reader. The actual proposed procedure for blob transaction processing uses a/the cryptographic commitment technique called [KZG](https://ethereum.org/en/roadmap/danksharding/#what-is-kzg) scheme which is an alternative to Merkle proofs. The KZG fits a polynomial equation to the data. [The commitment evaluates the polynomial at some secret data points. A prover would fit the same polynomial over the data and evaluate it at the same values, checking that the result is the same.](https://ethereum.org/en/roadmap/danksharding/#what-is-kzg)

## Dencun Upgrade- Shipping the Blobs to the Ethereum Mainnet

The [Dencun](https://medium.com/@kbaiiitmk/dencun-upgrade-goes-live-read-on-proto-danksharding-and-more-01b495ac8e32) hard fork was successfully activated at Ethereum block [19426589](https://etherscan.io/block/19426589), proposed on slot [8626178](https://beaconscan.com/slot/8626178), epoch [269568](https://beaconscan.com/epoch/269568), at 13:55 UTC, and finalized at 14:10 UTC. Now the new upgrade is intended to improve the Ethereum blockchain, including lowering fees, non-persistent storage options and faster transactions.

## What is Dencun?
Dencun is a name that denotes a set of upgrades to the consensus and execution layers. The consensus layer updates are called [Deneb](https://github.com/ethereum/consensus-specs/blob/dev/specs/deneb/fork.md), and the execution layer updates are called [Cancun](https://github.com/ethereum/execution-specs/blob/master/network-upgrades/mainnet-upgrades/cancun.md). The most important EIP in the Dencun upgrade was EIP-4844-ShardBlob Transactions.

The Dencun network upgrade was successfully activated on the Goerli testnet on January 17, Sepolia on January 30 and Holesky on February 7.

## EIP-4844 in Action

### Blob gas fee
Storage consumption by blobs is measured and priced using a distinct blob gas metering mechanism. Blob gas is independent of normal gas and has a separate set of rules. The fee for blob usage will be proportional to the number of blobs a transaction uses.

Each blob consumes specific units (2<sup>17</sup>) of blob gas. Blob fee calculation depends on a set of predefined constants and a set of values which are adjusted dynamically. We have the below constants defined:

`MAX_BLOB_GAS_PER_BLOCK - 786432`
`TARGET_BLOB_GAS_PER_BLOCK - 393216`

The MAX_BLOB_GAS_PER_BLOCK defines an upper limit on the number of blobs that can be accommodated in a block. As per these constants, the maximum number of blobs possible in a block will be (786432/217 ) = 6 blobs. The targetted number of blobs per block is `TARGET_BLOB_GAS_PER_BLOCK/Gas per Blob (393216 / 217) = 3`. This implies the protocol is targeting an average number of 3 blobs per block. If the number of blobs increases more than this target, there should be a mechanism to discourage the inclusion of blobs. Alternatively, if the number of blobs falls below the expected value, the protocol should encourage the usage of blobs. This is handled by the dynamic `base_fee_per_blob_gas` parameter, which is adjusted based on the `excess_blob_gas` value. The  `excess_blob_gas` holds the "extra" amount of blob gas, which is consumed relative to the "targeted" amount (3 blobs). If the `excess_blob_gas` increases, the `base_fee_per_blob_gas` also increases exponentially. As the cost increases, users will be discouraged from using blobs, eventually decreasing the number of blob transactions.

The blob fee for a transaction is calculated as

`Blob gas used by the transaction * BaseFeePerBlobGas`

The rate of change of `base_fee_per_blob_gas` is controlled by the `BLOB_BASE_FEE_UPDATE_FRACTION`  parameter.

### Block format updates
The inclusion of a new type of transaction allowing blob spaces has introduced some changes in the basic block structure, as shown below.

<div align="center">
<img src="https://github.com/ananthanir/4844-data-challenge/assets/25743008/f16d40bd-5984-4b18-82b3-7fc83d75efcf" width="50%" height="50%">
</div>


The block header has two new fields:
* `blob_gas_used` denotes the total amount of blob gas consumed by the transactions within the block.
* `excess_blob_gas` is a running total of blob gas consumed in excess of the target prior to the block. This is needed to compute the blob gas base fee.

The blob-carrying transactions, have new fields `max_fee_per_blob_gas` for calculating blob gas fees and `blob_versioned_hashes`, representing a list of hash outputs from `kzg_to_versioned_hash`.

<div align="center">
<img src="https://github.com/ananthanir/4844-data-challenge/assets/25743008/dc8f6ee7-9a72-48c4-abf2-3b9e4b8819d1" width="50%" height="50%">
</div>

## Key Insights
Though the Dencun upgrade was reflected in slot no [8626178](https://beaconscan.com/slot/8626178),  the blob transactions were not so common in the slots that followed. The block [19426589](https://etherscan.io/block/19426589) proposed at slot 8626178 had only one blob transaction with a single blob.

As per the blob size restrictions, a block can accommodate a maximum of 6 blobs, with a preferred target of 3 blobs. But the initial blocks witnessed only a lower number of blob-transactions. Block number [19426665](https://etherscan.io/block/19426665) has the first blob transaction, which had a full capacity of 6 blobs. Within a short span of time, blob transactions became prominent in the mainnet. The below diagram shows the blob usage per block, during a timeframe hours after the Dencun upgrade was shipped.

<div align="center">
<img src="https://github.com/ananthanir/4844-data-challenge/assets/25743008/65be1cd9-c379-42c0-a250-af7a89d0b207" width="80%" height="80%">
</div>

To get a detailed view of blob usage per block, kindly check the graphs available [here](https://colab.research.google.com/drive/1z8TnAnyWbbYljQJQpC-JJEDWNhwApUtJ?usp=sharing). 

Most of the blocks were only filled till the target capacity of 3 blobs, leaving the excess_blob_gas field as zero. The occasional blocks filled till the full blob-capacity of 6 blobs raises the base fee which discourages adjacent blocks from using the blob capacity beyond the targeted limit.

<div align="center">
<img src="https://github.com/ananthanir/4844-data-challenge/assets/25743008/2a0acba2-c4e1-4186-94c7-031dbe4a4fb9" width="80%" height="80%">
</div>

The recent trend shows a consistent and increased frequency in the number of blobs. 

<div align="center">
<img src="https://github.com/ananthanir/4844-data-challenge/assets/25743008/ebabdc18-e976-47ab-b9db-1182de03730b" width="80%" height="80%">
</div>

This continued blob usage denotes its acceptance by the Ethereum community.

A study on EIP-4844's effect on consensus, focusing on fork frequency, revealed a possible increase in forks within blocks 19298476 to 20015665, although no consistent upward trend was observed. A notable spike in fork rate coincided with EIP-4844's implementation but was later attributed to an implementation bug. Further analysis is needed for a more comprehensive understanding; the analysis code is available [here](https://colab.research.google.com/drive/1RCdWuFqUv2lTJMFwQMADCxEVkA-Ld8eR?usp=sharing)

### Adoption

Within the first month itself all major L2 providers such as Base, Arbitrum, OP Mainnet, Scroll, Linea, zkSync, StarkNet has adopted blob transactions.

The following figure shows the overall blob submission to the Ethereum mainnet by various L2 providers.

<div align="center">
<img src="https://github.com/Kerala-Blockchain-Academy/4844-data-challenge/assets/25743008/1571ba23-82c7-4dbb-b084-fdc692271f51" width="60%" height="60%">
</div>

### Gas usage Vs Blob gas usage

Blob gas accounts only for the blob space consumed by a transaction. In addition to it, blob transactions may also have a gas fee, corresponding to the EVM computational effort.  

<div align="center">
<img src="https://github.com/ananthanir/4844-data-challenge/assets/25743008/8534b1f7-7840-4dcf-8ea7-d2a7ec24ea7d" width="80%" height="80%">
</div>

Though the blob allows more extensive storage at lower cost, the current inclusion of blobs has not caused any significant changes to the gas usage.  

## Conclusion
The Dencun Upgrade signifies a massive jump in Ethereum’s attempts to become a scalable and cost-effective public blockchain. Proto-Danksharding will be a significant upgrade in Ethereum history. The above-mentioned analysis confirms the increase in the adoption of blobs. This broad adoption signifies the role of Ethereum as a settlement layer for L2 protocols.  Adjusting the blob base fee manages the dynamic blob inclusion rates and helps avoid network congestion. 
  
The adoption of 4844 can reduce transaction costs and improve network throughput and scalability. EIP-4844, along with the other updates collectively, is expected to cause an increase in the user base of Ethereum.
</div>