**Concepts to explore:**
* Bits & (...)

*Fact:* The vast majority of online services rely on the Client/Server Paradigm.
* We take it for granted, but it has its problems.

**We trust all actions are performed as expected!** (meaning, we rely on a **black box** which we don't know its behavior to response to our request).

**Consequence**
* We have no **formal** proof that our money is not used by our bank in different purposes than the ones intended by you.
* We have no **formal** proof that our data is deleted from the server after we requested.
* We have no **formal** proof that our data is not delivered to third-parties.

**Status quo in centralized services**
* We trust the service/server.
* We can trust certification authority that *certifies* the process has been carried out as expected.
* There is no formal proof. We trust the authority that provides the certification of their validity.

**Question: Can we trust in third parties intrinsic in centralized services?**

**Important:** Whenever **TRANSPARENCY** is needed as a fundamental requirement for your implementation, blockchain is the viable alternative with respect to Client/Server.



**Transactions**
In blockchain, a **transaction** is the exchange (or agreement for an exchange) of an asset.
Transactions inside a blockchain can be represented as FSM (finite state machines) where a *valid transaction* means the change of state inside a finite state machine.

![[Pasted image 20250728092417.png]]

**Blockchain != Distributed Ledger Technology.**
* **Blockchain**: Data Structure used to implement a Distributed Ledgers
* **Distributed Ledger:** 

**Centralization vs Decentralization vs Distributed**
![[Pasted image 20250728093100.png]]

Does decentralization solve the centralization issue? *Well... no*

![[Pasted image 20250728093129.png]]

**Question:** If a *big* set of nodes is corrupted, wouldn't 

**In governance**
The idea of the blockchain is to move from the *centralized trust* paradigm (where a single person has the responsability of an action) to a *decentralized consensus* where multiple entities must verify the validity of a situation.
![[Pasted image 20250728093709.png]]

**Leger of transactions**
Understanding the data structure behind tracking operations.

A ledger of transaction can be seen as a *key:value* database where order of operations inside a blockchain is stored.

![[Pasted image 20250728093937.png]]
*Problem:* When we have a Ledger of transactions, information **takes time** to deliver the messages. We cannot expect information to stay the same because, in between passing ledger from one person to the other, other operations might happen (and will not be tracked because our ledger will not be available to write).
* *Class example:* ledger from one student to the other.

**Blockchain**
*Definition* A distributed ledger (difficult: trust to consensus) that can record transactions in an immutable, verifiable and permanent way (easy).

What transactions are recorded and in which order (ORDER)
* permissioned (a set of people can join the blockchain and perform mutations inside it) *isn't it against the decentralized technology?* 
	* **Trade-off: permissioned reduces the complexity of the problem but might have a set of corrupted players (ex. Amazon hat, Google hat, ...)**.
* permission-less (anyone can join the blockchain and perform mutations inside of it)

**Trustness is the fundamental nature & problem of blockchain & cryptocurrencies.**

**Consensus & honesty**
![[Pasted image 20250728100738.png]]

**How do we select what blocks are recorded in the blockchain and what is the order?**
* **Blockchain validation:** it is a fundamental tool that validates operations by *verifying those transactions are legal*. **How?** verifying the information is consistent to the (layer 1) protocol, not whether it is genuine with respect to other contexts.
* Consensus involves determining the ordering of events inside a blockchain - and agreeing on that order.

*Example attack:* A malicious user might fork, from the same euro, two different forks of the network. If he spends the same euro in two different forks, the longer fork "should be valid". Hence, if the longer chain "is *valid*", then we would be able to acquire assets without **complete** (**attack**).

**Technologies of a Blockchain**
* Hash Functions.
* Assymetric Encryption.
* Merkle Trees (Cryptographic data structure to prove transactions on a ...)
* Key-value Databases (Improving efficiencies of querying transactions)
* P2P communication protocols.
* Consensus.

*Downloading the blockchain:* A blockchain is a linked-list of transactions that, once you check the **integrity** of the blockchain, you can operate on it.
Now, you have to traverse the entire set of blockchain operations, in order to perform a validation $\implies O(n)$ time to check validation.
If we have billions of operations, it is *absurdly* expensive to check for integrity in the blockchain.
* The only assumption is the **GENESIS BLOCK** is valid.

**DB vs. Blockchain**
**CRUD -> CRAB**
* **CRUD:** Create-Read-Upload-Delete. Basically what the current internet paradigm is based on. It is related to REST architecture of website.
* **CRAB**: Create-Read-Append-Burn. 

**Privacy and Blockchain**


**Ethereum State Transition System**
![[Pasted image 20250728112942.png|500]]

**Smart Contracts**
``` TypeScript
pragma solidity >= 0.7.0 <0.9.0;

/**
* @title Storage
* @dev Store & retrieve value in a variable
*/
contract Storage {
	uint256 number;

	// Function to store a variable
	function store(uint256 num) public {
		number = num;
	}

	// Function to retrieve a number
	function retrieve() public view returns (uint256){
		return number;
	}

}

```
**Important:** Each Smart Contract has a defined address.

**The need for a specific component: oracles**



