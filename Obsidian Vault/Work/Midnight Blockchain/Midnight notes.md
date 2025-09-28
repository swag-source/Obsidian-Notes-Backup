## Kachina Protocol
![[Big-Picture.png|500]]

*Questions:*
1. ¿Donde se ve implementado este protocolo de Kachina en las funcionalidades de midnight?
2. ¿Cuál sería la diferencia en implementar un Smart Contract en Solidity con respecto a Midnight en términos de la demostración ZK? Es decir, en qué momento del contrato entra en juego el elemento de ZK.


**Foundational problem with Smart Contracts**
Smart Contracts, due to their nature, are transparent. That means, any user operating on the specific blockchain can see the information being exchanged.

Sensitive data might be exchanged via a Smart Contract, so parties involved might want to keep a level of privacy to the operation & secure information. Privacy-preserving contracts enable things like confidential financial transactions, private votes, or handling personal data in a decentralized way.

*“How can data confidentiality be maintained when information is, by design, visible to everyone?”​*

* Private Smart Contracts provide a solution to a decentralized & transparent infrastructure while implementing privacy elements that parties can use to exchange information.

**Kachina's unified framework**
Each application which implemented an instance of ZK required a distinct tailored protocol in order to exchange private information over a public infrastructure.

The purpose of Kachina was to unify a set of computations through Zero Knowledge in order to allow developers to build privacy-preserving applications without needing to design a **custom cryptographic protocol** from scratch.

*How does it achieve it?*

By abstracting the complexity of Zero Knowledge & providing primitives and composable building blocks, it enables developers to focus on the DApp development rather than the cryptographic implementation details & proofs.

Zero-knowledge proofs allow someone to prove a statement (like “this transaction follows the contract rules”) without revealing the underlying private data. By leveraging these proofs, Kachina contracts keep data secret but verifiably correct.

**Foundations behind Kachina**
**Universal Composition (UC) model**
The *UC* provides a formal framework based on cryptography to describe & prove security protocols.

In applicational terms, the UC model acts as a "plug-and-play" tool to guarantee security. If each component is UC-secure, then the interaction of these parts will be secure, hence the whole system.

In terms of privacy, the UC acts like a referee which handles secret inputs from different parties & provides the correct output results based on these inputs, **always** maintaining the privacy of these input values (the only leak is the expected output).

**Proposed Smart Contract architecture**
Kachina splits a contract in two parts:
1. **Public state:** visible by anyone, includes commitment identifiers, public keys
2. **Private state:** user's secret data, balances, private inputs, private keys.

These contracts update both public & private state together in a coordinated way.
1. *Updates their own private state action*.
2. *Prepare a Zero Knowledge proof that the private state is valid with respect to the contract's rules*. 

* Philosphy -> **"I have a valid proof that my private state and input are valid that allowing me to modify the public state of the contract, but I won't reveal those values."**

Once we disclose this statement (providing a proof), we attach the proof to the transaction.

**The network then verifies this zero-knowledge proof based on the public state of the ledger**

If there's an inconsistency between the proof & the public state of the ledger, then the network will know that operation is invalid, even if they don't know which values make the transaction invalid *per-se*.

This architecture based on decentralization + zero knowledge implements the role of **ideal trusted referee** we proposed previously, returning valid states without exposing the actual values that modified the ledger state.


