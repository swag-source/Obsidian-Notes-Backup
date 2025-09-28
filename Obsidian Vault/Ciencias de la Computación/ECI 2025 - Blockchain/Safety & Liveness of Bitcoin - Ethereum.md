We started from the point of view that we must exchange information with a *server* and that server is a **black box**.
* We do not trust **black boxes**.

The fundamental question is: *how do we go from TRUST to CONSENSUS?*

**Protocol:** Determines the operations a user can do in a set of rules

Now, in order to store that set of transactions, we need a **ledger**. In a distributed environment, we need everyone to agree on the order of the transactions in a distributed ledger $\implies$ consensus between everyone about a **reality**. Given the asynchronous nature of the blockchain, we must implement an agreement of ledger between parts.

To store that set of transactions throughout the history of our structure, we need a **block** with a history of those transactions. Those transactions must be proved to be valid, hence, we have a **Merkle Root** which is obtained as the hashing of the set of all operations inside the block.

*Why do we need a Merkle Root?* Because we don't want to **trust**, we want to verify by ourselves the integrity of the blockchain. 

![[Pasted image 20250731091302.png]]
Now, we can have multiple chains, but how do we decide which is the correct one?

**Longest chain**
When we fork from a branch in a blockchain, there's a different story being told from the main story. Because chains are a set of operations with different agreements on the protocol, the valid chain will be the one where the majority of the parts agree.

Hence, the longest chain will be considered the 

*Attacks:* 51% attack. We can build privately a history of longest chain and then expose it to the network. If we do this, if my chain is the longest, I can inject a set of operations which benefit the attacker to exploit *reality*.

**Leader**
(...)

**Verifiable Random Function (VRF)**
In Cryptography, a *Verifiable Random Function* provides a proof that a user calculated correctly a value without exposing the actual value & his identity. 
It consists of the user committing with a *public key* with his result & then, when proving his identity, signing with the *private key.*
* *Verifiable:* Anyone can verify that the random value was computed correctly using the public key.
* *Random:* The output is unpredictable and uniformly distributed.
* *Function:* Given the same input, it always produces the same output (deterministic).

**Ethereum**
We understand a blockchain as a State Machine which is modified over time from one valid state $\sigma_{t} \rightarrow \sigma_{t+1}$ , instead of a set of blocks, chained one to the other.

![[Pasted image 20250731094058.png]]
In terms of analysis, Ethereum can be seen as a *World State* $\sigma_{t}$ where every user possesses a state in time & will evolve through transactions.

![[Pasted image 20250731094223.png|500]]

**Gas & fee**
**Gas:** How much it costs to perform a single computation inside the Ethereum blockchain. Gas is used to pay validators, for example, for providing computational resources to the blockchain. Additionally, depending on the difficulty of a Smart Contract, more or less gas will be needed (relation to complexity).

**Why Gas Exists:**
1. **Resource Metering**: Prevents infinite loops and DoS attacks
2. **Priority Mechanism**: Higher gas price = faster transaction processing
3. **Economic Security**: Makes attacks expensive

**Gas Components:**
- **Gas Limit**: Maximum gas you're willing to spend on a transaction
- **Gas Price**: How much you pay per unit of gas (in GWEI)
- **Gas Used**: Actual gas consumed by the transaction
- **Total Fee**: Gas Used × Gas Price

*Measurement unit:* GWEI (unit of gas inside the blockchain) is a small unit of the cryptocurrency ether (ETH), equal to one billionth of an ether $(1 \times 10^{-9})$.

**Address of account**
**EOA (Externally owned account)**
* Private key -> Public key -> Address (160 bits)
**Contract Account**
* Sender -> Nonce -> Address (160 bits)

**Types of Nonce**
In Ethereum, we have two types of nonce:
1. The same nonce utilized on PoW as Bitcoin, to prove a specific person solved the hash puzzle.
2. The Program Counter/Account nonce that each address has to track how many operations it performed (does not include received transactions).









**What is the State of the Tree?**
**State Tree (Patricia Merkle Tree)**
In Ethereum's context (as you noted with the state machine σₜ → σₜ₊₁), the Patricia Merkle Tree serves as the **State Tree** that stores:
- Account balances.
- Contract storage.
- Contract code.
- Account nonces.

