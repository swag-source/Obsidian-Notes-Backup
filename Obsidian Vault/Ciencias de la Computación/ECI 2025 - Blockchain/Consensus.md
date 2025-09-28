Consensus is the main technical ingredient that leverages the value of blockchain.

In essence.

You don't know if some components of a decentralized network are behaving as expected. But we want to have a set of general values of **correctly behaving components**
* **Agreement:**
* **Termination:**
* **Validity:** 

**Message passing (Synchronous vs. Asynchronous)**
**Synchronous**
* Messages will be delivered within a bounded amount of time.
* Protocols can be organized in rounds.
**Asynchronous**
* There's no upper bound to the amount of time in which a message will be delivered.


*Fundamental result on asynchronous: Even a single faulty process makes it impossible to reach consensus among deterministic asynchronous processes.* $\implies$ Non termination.
* Meaning, in an asynchronous communication, 

![[Pasted image 20250730091950.png]]

(Byzantine problem & relation to blockchain)


**Proof of stake**
* Accumulation of stake is difficult because, due to the nature of how bitcoin is obtained, computational power is expensive and hence, how difficult it is to obtain the asset.
* If you invest in a system your rationale interest is that the system works properly.
*Proof of stake: Ethereum*
*Proof of work: Bitcoin*

**The "essence of PoW**
What we check if
$$H(\text{prev hash, merkle root, nonce)} < T)$$
* *Prev hash: I'm connected to a past transaction*.
* *Merkle Root: I know the validity of the transaction*.
* *Nonce: I have found the value which properly generates a valid block*.


**Why cheating is VIRTUALLY impossible**
![[Pasted image 20250730135929.png]]
Given that bitcoin blocks are mined, on average, every 10 minutes, if an attacker wants to overwrite a blockchain block $x$ (assume we have $n$ blocks in total), he would have to overwrite a total of $n - x$ blocks.

While the attacker is working to rewrite those $n−x$ blocks, the **honest network doesn't stop.** The legitimate miners continue extending the chain at the same 10-minute average rate.

**The Race Against Time:**
- **Attacker's task**: Must mine $n−x$ blocks faster than the honest network mines new blocks
- **Network's advantage**: Continues growing the legitimate chain while attacker works on their alternative

