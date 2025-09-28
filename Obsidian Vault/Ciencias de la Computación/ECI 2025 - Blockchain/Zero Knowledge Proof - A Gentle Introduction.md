What's ZK?

A Zero-Knowledge proofs consists on proving another party that some given statement $P(x)$ without conveying the verifier any information beyond the mere fact of that statement's truth.

*Observation:* It is trivial to prove possession simply by showing it. What is not trivial is proving the existence without showing the element $x$ such that $P(x)$ holds true.

![[Pasted image 20250801092106.png||500]]

The idea is, repeating this fundamental exercise reduces the probability of Alice "guessing" the choice is negligible $\implies (\frac{1}{2})^{k}$ where $k$ is the number of elements required to prove the statement $P$.

**SNARKS**
**S**uccint
**N**on interactive
**AR**guments of
**K**nowledge

... a *succint* proof that a certain state is true

*Example statement:* "I know an $m$ such that SHA256($m$) = 0"

* **Snark:** the proof is *"short"* & "fast" to verify.
* 

**zk-SNARKS:** the proof "reveals nothing" about the statement except what is already known and weather it is true or false.
**Private Tx on a public blockchain:**
* Tornado cash, Zcash, IronFish (*fully privacy preserving transactions*).
* Private Dapps: Aleo.
**Compliance:
* Private proofs of solvency & compliance.
* Zero-knowledge taxes (we might want to be in favor of taxes without revealing my income, might be due to security situations).
**Scalability:** Rollup systems with validity proofs.


# Arithmetic Circuits and Argument Systems
## Arithmetic Circuits: Formal Definition

**Setup:** Fix a finite field $\mathcal{F} = {0, 1, \ldots, p-1}$ for prime $p > 2$.
**Definition:** An arithmetic circuit $C : \mathcal{F}^n \rightarrow \mathcal{F}$ is a directed acyclic graph (DAG) where:
- **Input nodes:** Labeled with field elements $1, x_1, x_2, \ldots, x_n$
- **Internal nodes:** Labeled with operations $+$, $-$, or $\times$
- **Output node:** Single node representing the circuit's output
- **Computation:** Each internal node computes its operation on inputs from predecessor nodes
## Key Properties and Complexity Measures
### Size and Depth
- **Size:** Total number of nodes (or gates) in the circuit
- **Depth:** Length of longest path from input to output
- **Degree:** Maximum degree of any polynomial computed at intermediate nodes

### Arithmetic vs Boolean Circuits
Unlike Boolean circuits operating over ${0,1}$, arithmetic circuits:
- Operate over larger fields, enabling more efficient polynomial computations
- Natural for algebraic problems and polynomial evaluation
- Gates can have unbounded fan-in for $+$ operations
## Circuit Satisfiability and R1CS
### Rank-1 Constraint System (R1CS)
A fundamental representation where circuit satisfiability reduces to: $$\mathbf{A} \cdot \mathbf{z} \circ \mathbf{B} \cdot \mathbf{z} = \mathbf{C} \cdot \mathbf{z}$$

Where:

- $\mathbf{z} = (1, x_1, \ldots, x_n, w_1, \ldots, w_m)$ is the witness vector
- $\mathbf{A}, \mathbf{B}, \mathbf{C}$ are constraint matrices
- $\circ$ denotes element-wise (Hadamard) product
- Each row represents one constraint from the circuit

### From Circuits to R1CS
Each gate imposes constraints:
- **Addition gate:** $z_k = z_i + z_j$ becomes $0 \cdot \mathbf{z} \circ 0 \cdot \mathbf{z} = (z_i + z_j - z_k) \cdot \mathbf{z}$
- **Multiplication gate:** $z_k = z_i \times z_j$ becomes $z_i \cdot \mathbf{z} \circ z_j \cdot \mathbf{z} = z_k \cdot \mathbf{z}$

## Connection to Argument Systems
### Zero-Knowledge Proofs
Arithmetic circuits form the foundation of modern zero-knowledge proof systems:
**Goal:** Prove knowledge of witness $\mathbf{w}$ such that $C(x, \mathbf{w}) = y$ without revealing $\mathbf{w}$.

### SNARKs (Succinct Non-Interactive Arguments of Knowledge)
**Key Systems:**
- **Groth16:** Uses quadratic arithmetic programs (QAPs) - polynomial encoding of R1CS
- **PLONK:** Uses permutation arguments and polynomial commitments
- **Bulletproofs:** Uses inner-product arguments for range proofs

**Pipeline:**
1. **Circuit Compilation:** Convert computation to arithmetic circuit
2. **Constraint Generation:** Transform to R1CS or similar representation
3. **Polynomial Encoding:** Represent constraints as polynomial equations
4. **Cryptographic Compilation:** Apply cryptographic transformations (polynomial commitments, etc.)

### STARKs (Scalable Transparent Arguments of Knowledge)
**Approach:**
- Use **Algebraic Intermediate Representation (AIR)** instead of R1CS
- Leverage **Fast Reed-Solomon Interactive Oracle Proofs (FRI)**
- Enable transparent (no trusted setup) and post-quantum secure proofs

## Practical Applications
### Blockchain and Cryptocurrency
- **Privacy-preserving transactions:** Hide transaction amounts/recipients
- **Scalability:** Compress multiple transactions into single proof
- **Smart contract verification:** Prove correct execution without revealing inputs

### Examples:
- **Zcash:** Uses Groth16 SNARKs for shielded transactions
- **StarkNet:** Uses STARKs for Layer 2 scaling
- **Tornado Cash:** Uses SNARKs for mixing services

### Other Applications
- **Verifiable computation:** Outsource computation with integrity guarantees
- **Private machine learning:** Prove model inference without revealing model/data
- **Regulatory compliance:** Prove compliance without revealing sensitive data

## Advanced Topics
### Polynomial Commitment Schemes
- **KZG commitments:** Efficient for univariate polynomials
- **FRI:** Transparent alternative for multivariate settings
- **IPA (Inner Product Arguments):** Used in Bulletproofs

### Circuit Optimizations
- **Gate reduction:** Minimize number of multiplication gates (most expensive)
- **Depth reduction:** Parallelize computation paths
- **Field arithmetic:** Optimize for specific field characteristics

### Recursive Proof Composition
- **Proof recursion:** Verify one proof inside another circuit
- **Applications:** Blockchain compression, incremental computation
- **Challenges:** Circuit-friendly hash functions, elliptic curve operations

## Research Frontiers
### Efficiency Improvements
- **Lookup arguments:** Efficient range checks and table lookups
- **Custom gates:** Domain-specific optimizations
- **Hardware acceleration:** FPGA/ASIC implementations

### Theoretical Advances
- **Post-quantum security:** Lattice-based and hash-based constructions
- **Constant-size proofs:** Independent of circuit/witness size
- **Universal composition:** Security under arbitrary protocol composition

This foundation enables sophisticated cryptographic protocols that balance efficiency, security, and functionality across diverse applications from blockchain systems to privacy-preserving machine learning.
