*Question:* 

*Response:*
## Scenario
- **University of Example** wants to issue digital diplomas
- **Alice** graduates and receives a digital diploma
- **Employer** wants to verify Alice's diploma
---
## Phase 1: Setup - Creating DIDs and DID Documents

### 1.1 University Creates Their DID

**Step 1: Generate Keys**
```javascript
// University generates key pairs locally
const universityKeys = {
  signingKey: {
    privateKey: "ed25519_private_key_xyz789",
    publicKey: "ed25519_public_key_abc123"
  },
  encryptionKey: {
    privateKey: "x25519_private_key_def456", 
    publicKey: "x25519_public_key_ghi789"
  }
};
```

**Step 2: Create DID**
```javascript
// University chooses DID method (let's use did:web for simplicity)
const universityDID = "did:web:university-of-example.edu";
```

**Step 3: Create DID Document**
```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1"
  ],
  "id": "did:web:university-of-example.edu",
  "verificationMethod": [
    {
      "id": "did:web:university-of-example.edu#signing-key-1",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:web:university-of-example.edu",
      "publicKeyMultibase": "zH3C2AVvLMv6gmMNam3uVAjZpfkcJCwDwnZn6z3wXmqPV"
    },
    {
      "id": "did:web:university-of-example.edu#encryption-key-1", 
      "type": "X25519KeyAgreementKey2020",
      "controller": "did:web:university-of-example.edu",
      "publicKeyMultibase": "z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH"
    }
  ],
  "authentication": [
    "did:web:university-of-example.edu#signing-key-1"
  ],
  "assertionMethod": [
    "did:web:university-of-example.edu#signing-key-1"
  ],
  "keyAgreement": [
    "did:web:university-of-example.edu#encryption-key-1"
  ]
}
```

**Step 4: Publish DID Document**
```javascript
// For did:web, this means hosting at:
// https://university-of-example.edu/.well-known/did.json
await hostDIDDocument("https://university-of-example.edu/.well-known/did.json", didDocument);
```

### 1.2 Alice Creates Her DID

Alice creates her own DID for her digital wallet:

```json
{
  "id": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
  "verificationMethod": [{
    "id": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK#z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
    "type": "Ed25519VerificationKey2020", 
    "controller": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
    "publicKeyMultibase": "z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK"
  }],
  "authentication": ["#z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK"],
  "assertionMethod": ["#z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK"]
}
```

---
## Phase 2: Credential Issuance

### 2.1 University Issues Diploma to Alice

**Step 1: Create Credential Data**
```javascript
const credentialData = {
  "@context": [
    "https://www.w3.org/2018/credentials/v1",
    "https://www.w3.org/2018/credentials/examples/v1"
  ],
  "type": ["VerifiableCredential", "UniversityDegreeCredential"],
  "issuer": "did:web:university-of-example.edu",
  "issuanceDate": "2024-01-15T10:30:00Z",
  "credentialSubject": {
    "id": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
    "degree": {
      "type": "Bachelor of Science",
      "name": "Computer Science"
    },
    "gpa": "3.8"
  }
};
```

**Step 2: Sign the Credential**
```javascript
// University software implementation
async function issueCredential(credentialData) {
  // 1. Hash the credential data
  const dataHash = sha256(JSON.stringify(credentialData));
  
  // 2. Sign with university's private key
  const signature = ed25519.sign(dataHash, universityKeys.signingKey.privateKey);
  
  // 3. Create the complete VC with proof
  const verifiableCredential = {
    ...credentialData,
    "proof": {
      "type": "Ed25519Signature2020",
      "created": "2024-01-15T10:30:00Z",
      "verificationMethod": "did:web:university-of-example.edu#signing-key-1",
      "proofPurpose": "assertionMethod", 
      "proofValue": signature
    }
  };
  
  return verifiableCredential;
}
```

**Step 3: Deliver to Alice**
The university sends the complete VC to Alice's digital wallet.

---

## Phase 3: Credential Verification (The Full Pipeline)

When Alice presents her diploma to an employer, here's the complete verification pipeline:

### 3.1 Alice Creates a Presentation

```javascript
// Alice's wallet software
async function createPresentation(vc, challenge) {
  const presentation = {
    "@context": ["https://www.w3.org/2018/credentials/v1"],
    "type": ["VerifiablePresentation"],
    "verifiableCredential": [vc],
    "holder": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK"
  };
  
  // Alice signs the presentation with her key
  const presentationHash = sha256(JSON.stringify(presentation));
  const signature = ed25519.sign(presentationHash, alicePrivateKey);
  
  return {
    ...presentation,
    "proof": {
      "type": "Ed25519Signature2020",
      "created": new Date().toISOString(),
      "verificationMethod": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK#z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
      "proofPurpose": "authentication",
      "challenge": challenge,
      "proofValue": signature
    }
  };
}
```

### 3.2 Employer's Verification Process

**Step 1: DID Resolution Implementation**
```javascript
async function resolveDID(did) {
  const method = did.split(':')[1]; // Extract method (web, key, etc.)
  
  switch(method) {
    case 'web':
      // For did:web, convert DID to HTTPS URL
      const domain = did.split(':')[2];
      const url = `https://${domain}/.well-known/did.json`;
      const response = await fetch(url);
      return await response.json();
      
    case 'key':
      // For did:key, derive DID Document from the key itself
      const publicKey = did.split(':')[2];
      return generateDIDDocumentFromKey(publicKey);
      
    case 'ethr':
      // For did:ethr, query Ethereum blockchain
      return await queryEthereumRegistry(did);
      
    default:
      throw new Error(`Unknown DID method: ${method}`);
  }
}
```

**Step 2: Complete Verification Function**
```javascript
async function verifyPresentation(presentation) {
  console.log("=== STARTING VERIFICATION PIPELINE ===");
  
  // STEP 1: Verify the presentation itself
  console.log("1. Verifying presentation signature...");
  const holderDID = presentation.holder;
  const holderDIDDoc = await resolveDID(holderDID);
  
  const holderVerificationMethod = holderDIDDoc.verificationMethod.find(
    vm => vm.id === presentation.proof.verificationMethod
  );
  
  const presentationValid = ed25519.verify(
    presentation.proof.proofValue,
    sha256(JSON.stringify(presentation)),
    holderVerificationMethod.publicKeyMultibase
  );
  
  if (!presentationValid) {
    throw new Error("Presentation signature invalid");
  }
  console.log("✓ Presentation signature valid");
  
  // STEP 2: Verify each credential in the presentation
  for (const vc of presentation.verifiableCredential) {
    console.log("2. Verifying credential...");
    
    // Extract issuer DID
    const issuerDID = vc.issuer;
    console.log(`   Issuer DID: ${issuerDID}`);
    
    // Resolve issuer's DID Document
    console.log("   Resolving issuer DID Document...");
    const issuerDIDDoc = await resolveDID(issuerDID);
    console.log("   ✓ DID Document resolved");
    
    // Find the verification method used for signing
    const verificationMethodId = vc.proof.verificationMethod;
    console.log(`   Looking for verification method: ${verificationMethodId}`);
    
    const verificationMethod = issuerDIDDoc.verificationMethod.find(
      vm => vm.id === verificationMethodId
    );
    
    if (!verificationMethod) {
      throw new Error("Verification method not found in DID Document");
    }
    console.log("   ✓ Verification method found");
    
    // Check if this verification method is authorized for assertion
    const canAssert = issuerDIDDoc.assertionMethod.includes(verificationMethodId) ||
                     issuerDIDDoc.assertionMethod.includes(`#${verificationMethod.id.split('#')[1]}`);
    
    if (!canAssert) {
      throw new Error("Verification method not authorized for assertion");
    }
    console.log("   ✓ Verification method authorized for assertion");
    
    // Extract public key from verification method
    const publicKey = verificationMethod.publicKeyMultibase;
    console.log("   ✓ Public key extracted");
    
    // Verify the credential signature
    const credentialData = {...vc};
    delete credentialData.proof; // Remove proof for verification
    
    const credentialHash = sha256(JSON.stringify(credentialData));
    const signatureValid = ed25519.verify(
      vc.proof.proofValue,
      credentialHash, 
      publicKey
    );
    
    if (!signatureValid) {
      throw new Error("Credential signature invalid");
    }
    console.log("   ✓ Credential signature valid");
  }
  
  console.log("=== VERIFICATION COMPLETE ===");
  return true;
}
```

---

## Phase 4: Information Flow and Resolution

### 4.1 The Complete Information Flow

```
1. CREDENTIAL PRESENTATION
   Alice → Employer: Verifiable Presentation

2. DID RESOLUTION CHAIN
   Employer → DID Resolver: "Resolve did:key:z6Mkha..."
   DID Resolver → Employer: Alice's DID Document
   
   Employer → DID Resolver: "Resolve did:web:university-of-example.edu"
   DID Resolver → University Website: GET /.well-known/did.json
   University Website → DID Resolver: University DID Document
   DID Resolver → Employer: University DID Document

3. CRYPTOGRAPHIC VERIFICATION
   Employer → Crypto Library: verify(signature, data, publicKey)
   Crypto Library → Employer: true/false

4. TRUST DECISION
   Employer → Trust Registry: "Do I trust University of Example?"
   Trust Registry → Employer: "Yes, accredited institution"
   
   Result: Employer accepts Alice's diploma as valid
```

### 4.2 Where Each Implementation Lives

| Component | Implementation Location | Example |
|-----------|------------------------|---------|
| **DID Methods** | DID Method Specifications + Libraries | `did-resolver` library |
| **DID Resolution** | Universal Resolver or local resolvers | `https://dev.uniresolver.io/` |
| **Cryptographic Operations** | Crypto libraries | `@noble/ed25519`, `crypto.subtle` |
| **VC Processing** | VC libraries | `@digitalcredentials/vc`, `jsonld-signatures` |
| **Verification Methods** | Static data in DID Documents | JSON hosted on web servers |
| **Trust Frameworks** | Trust registries, governance frameworks | EBSI, Indy networks |

### 4.3 Error Handling and Edge Cases

```javascript
async function robustVerification(presentation) {
  try {
    // Network issues during DID resolution
    const didDoc = await resolveDID(issuerDID);
  } catch (networkError) {
    // Fallback to cached DID Document or fail gracefully
    console.log("Using cached DID Document due to network issue");
  }
  
  // Handle verification method rotation
  if (verificationMethod.revoked) {
    throw new Error("Verification method has been revoked");
  }
  
  // Check credential expiration
  if (vc.expirationDate && new Date() > new Date(vc.expirationDate)) {
    throw new Error("Credential has expired");
  }
  
  // Verify credential subject matches presentation holder
  if (vc.credentialSubject.id !== presentation.holder) {
    throw new Error("Credential subject doesn't match presentation holder");
  }
}
```

---

## Key Takeaways

1. **Verification Methods** are just configuration data that tells software which keys to use
2. **DID Resolution** is the bridge between DIDs and their cryptographic material
3. **Multiple layers of verification** happen: presentation signature, credential signature, authorization checks
4. **Implementation is distributed** across many libraries and services
5. **Trust decisions** ultimately depend on governance frameworks beyond just cryptography

The "magic" happens when all these pieces work together - DIDs provide persistent identity, verification methods provide the cryptographic material, and the resolution process connects them all in a trustless, verifiable way.

---

*Question: how does each field from the DID is used? In what context does this information "solve" a problem?*

Based on this DID by Midnames:
```JSON
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1"
  ],
  "id": "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453",
  "updated": "2019-06-30T12:00:00Z",
  "authentication": [
    "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453#keys-1",
    {
      "id": "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453#keys-2",
      "type": "BIP32-Ed25519",
      "controller": [
        "did:midnight:5Ee76017be7F983a520a778B413758A9DB49cBe9",
        "did:midnight:9861eE37Ede3dCab070DF227155D86A7438d8Ed2"
      ],
      "publicKeyHex": "0x03a835599850544b4c0a222d594be5d59cf298f5a3fd90bff1c8caa064523745f3"
    }
  ],
  "verificationMethod": [
    {
      "id": "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453#keys-1",
      "type": "BIP32-Ed25519",
      "controller": "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453",
      "publicKeyHex": "0xfbf38de9fb40edcdab412094d24fa39a314f3d3f52f5860e2509c32522eda30161fe70dfc9f90434d64bd976ede4f112d4f2d8e34d28fe48281663219d2ddac6"
    },
    {
      "id": "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453#keys-1",
      "type": "BIP32-Ed25519",
      "controller": "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453",
      "AdaAddress": "addr1qxjq9aj8hy29jkp9dxeepe88ksayl4kqw7qe8et33j6ucxmj2ldj3f0f2l3xrk8ep7hwvde3wa8l9w4wkp8wxfshta2sya6pxt"
    }
  ],
  "service": [
    {
      "id": "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453#some-service",
      "type": "SomeServiceType",
      "serviceEndpoint": "Some URL"
    }
  ],
  "credentials": [
    {
      "data": "debc879591e984d2f7521a414d1264a79135ea62fe97ad7abfffbaa2efd485ca",
      "publicKeyMultibase": "-----BEGIN RSA PUBLIC KEY-----\nMIIBCgKCAQEAs7Z/wvbS0Cg2AkdPJJ/cd8inoNUNJAZAIUlJPosyVruwMHLT707+\n6VTzV4qSQRMVQ1IJe22hQGLYqGvdN6TrXU5X3DsyyJxkBgHd35tOTSrUZDKOS7gX\n+yfj6YqRZvi+2Xfegj5kJX2hT/EOfYWO1KbFpjM+zovOQ9Um/ljwWsj9019Wv76m\nWhlpepKnR7k8tjHLdlM6iksbQltEpq79r2HEYj9hRKCoV5d1uWYd7906K1asN0zh\n8XroQESwu8Tp/kIhvXyP4WjxOJj2lh5ZpjtrJ3Qbk9ZPF7KNcAmEgqBo6fDz1Z9Q\ndlp6HTc2xuKPN1h913i5GdamCHpHphucMwIDAQAB\n-----END RSA PUBLIC KEY-----\n"
    }
  ]
}
```
*Response:*
## 1. `@context` - The Translation Dictionary

### What It Is

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1"
  ]
}
```

### Fundamental Purpose

**Problem**: Different systems use different terms for the same concept. How do we ensure everyone interprets "verificationMethod" the same way?

**Solution**: `@context` is like a **translation dictionary** that tells software exactly how to interpret each field.

### Real-World Analogy

Think of international business contracts. When you write "payment in 30 days," different countries might interpret this differently. The `@context` is like including a definitions section that says "30 days means 30 calendar days from invoice date, excluding weekends."

### In Your Midnight Implementation

```javascript
// Without @context - ambiguous
{
  "type": "Ed25519VerificationKey2020"  // What does this mean exactly?
}

// With @context - precise meaning
{
  "@context": "https://w3id.org/security/suites/ed25519-2020/v1",
  "type": "Ed25519VerificationKey2020"  // Now we know: go to that URL for exact specification
}
```

### Why It Matters

- **Interoperability**: Your Midnight DID works with Ethereum DIDs, Bitcoin DIDs, etc.
- **Evolution**: New verification methods can be added without breaking old ones
- **Precision**: No ambiguity about what fields mean

---

## 2. `id` - The Unique Global Address

### What It Is

```json
{
  "id": "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453"
}
```

### Fundamental Purpose

**Problem**: How do we create a globally unique identifier that no one controls and everyone can verify?

**Solution**: The `id` is like a **permanent global address** that works across all systems.

### Real-World Analogy

- **Email addresses**: `john@gmail.com` - unique globally, tied to a service provider
- **DID**: `did:midnight:abc123` - unique globally, **not tied to any company**

### DID Method Breakdown

```
did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453
│   │        │
│   │        └── Identifier (your unique ID on Midnight)
│   └── Method (how to resolve this DID)
└── Scheme (always "did")
```

### In Your Midnight Implementation

Your DID tells the world:

- "This identity exists on the Midnight blockchain"
- "To verify anything about this identity, check the Midnight ledger"
- "The unique identifier is d36d6f76-e463-4e48-a97e-908edaee6453"

### Why This Matters

```javascript
// Traditional identity - fragile
{
  email: "john@company.com",  // What if company shuts down?
  username: "john_smith_42"   // What if platform changes rules?
}

// DID identity - resilient
{
  id: "did:midnight:abc123"  // Permanent, no single point of failure
}
```

---

## 3. `controller` - Who's in Charge

### What It Is

```json
{
  "id": "did:example:alice",
  "controller": "did:example:alice"  // Alice controls her own DID
}

// Or delegated control
{
  "id": "did:example:company-laptop",  
  "controller": "did:example:company"  // Company controls laptop's DID
}
```

### Fundamental Purpose

**Problem**: Who has the authority to update this DID document?

**Solution**: `controller` explicitly defines who can make changes.

### Real-World Scenarios

#### Scenario 1: Personal DID (Self-Sovereign)

```json
{
  "id": "did:midnight:alice",
  "controller": "did:midnight:alice"  // Alice controls herself
}
```

**Use Case**: Alice's personal identity - only she can update her keys or add new verification methods.

#### Scenario 2: Corporate Asset

```json
{
  "id": "did:midnight:company-server-1",
  "controller": "did:midnight:acme-corp"  // Company controls the server
}
```

**Use Case**: Company-owned devices/assets - IT department (acting as company DID) can update server credentials.

#### Scenario 3: Multi-Party Control

```json
{
  "id": "did:midnight:joint-account", 
  "controller": [
    "did:midnight:alice",
    "did:midnight:bob"
  ]
}
```

**Use Case**: Shared resources requiring multiple approvals.

### In Your Implementation Context

When your Midnight DID simulator applies operations:

```javascript
// Only the controller can do this:
sim.applyOperation(
  OperationBuilder.addVerificationMethod(...)
);
```

The blockchain would verify: "Is the transaction signer one of the controllers?"

---

## 4. `verificationMethod` - The Cryptographic Toolbox

### What It Is

```json
{
  "verificationMethod": [
    {
      "id": "did:midnight:alice#key-1",
      "type": "Ed25519VerificationKey2020", 
      "controller": "did:midnight:alice",
      "publicKeyMultibase": "z6MkpTHR8VNs..."
    }
  ]
}
```

### Fundamental Purpose

**Problem**: How do we enable cryptographic operations (signing, encryption, authentication) for this identity?

**Solution**: `verificationMethod` is a **toolbox of cryptographic capabilities**.

### Real-World Analogy

Think of your physical wallet:

- **Driver's License**: For proving identity (authentication)
- **Credit Cards**: For making purchases (assertions/transactions)
- **Business Cards**: For sharing contact info (key agreement/communication)
- **Security Badge**: For accessing restricted areas (capability invocation)

Each verification method is like a different card in your wallet - same person, different use cases.

### Why Multiple Verification Methods?

#### Security Separation

```json
{
  "verificationMethod": [
    {
      "id": "#daily-login-key",      // Low security, frequently used
      "type": "Ed25519VerificationKey2020"
    },
    {
      "id": "#credential-signing-key", // High security, HSM-backed  
      "type": "Ed25519VerificationKey2020"
    },
    {
      "id": "#emergency-recovery-key", // Ultra-high security, offline storage
      "type": "Ed25519VerificationKey2020"  
    }
  ]
}
```

#### Cryptographic Diversity

```json
{
  "verificationMethod": [
    {
      "id": "#signing-key",
      "type": "Ed25519VerificationKey2020"  // For signatures
    },
    {
      "id": "#encryption-key", 
      "type": "X25519KeyAgreementKey2020"   // For encryption (different math)
    }
  ]
}
```

### In Your Midnight Implementation

```javascript
const midnamesVerificationElement = {
  id: "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453#keys-1",
  type: VerificationMethodType.Ed25519VerificationKey2020,
  publicKey: publicKeyMultibaseToBytes(...)  // The actual cryptographic material
};
```

This tells the world: "Alice has an Ed25519 public key, here it is, you can use it to verify her signatures."

---

## 5. `authentication` - Proving "This Is Really Me"

### What It Is

```json
{
  "authentication": [
    "did:midnight:alice#daily-login-key"
  ]
}
```

### Fundamental Purpose

**Problem**: How do we prove that someone actually controls this DID?

**Solution**: `authentication` specifies which keys can prove DID ownership.

### Real-World Example: Hospital Login

#### The Challenge

```javascript
// Dr. Chen arrives at work
// Hospital system asks: "Prove you're really Dr. Chen"
```

#### The Solution

```javascript
// 1. Hospital sends challenge
const challenge = "prove-ownership-of-did:midnight:dr-chen-" + randomNonce();

// 2. Dr. Chen signs with authentication key
const proof = sign(challenge, drChenPrivateKeys.authentication);

// 3. Hospital verifies using authentication public key
const drChenDID = await resolveDID("did:midnight:dr-chen");
const authKey = drChenDID.verificationMethod.find(
  vm => drChenDID.authentication.includes(vm.id)
);
const isValid = verify(proof, challenge, authKey.publicKeyMultibase);

if (isValid) {
  console.log("✓ Dr. Chen authenticated - grant system access");
}
```

### Why Not Just Use Any Key?

**Security principle**: Not all keys should be used for everything.

```json
{
  "verificationMethod": [
    {
      "id": "#daily-auth",           // ✅ Used frequently, medium security
      "type": "Ed25519VerificationKey2020"
    },
    {
      "id": "#prescription-signing", // ❌ Should NOT be used for daily login
      "type": "Ed25519VerificationKey2020"  // High security, legal liability
    }
  ],
  "authentication": ["#daily-auth"],        // Only this key for authentication
  "assertionMethod": ["#prescription-signing"] // Only this key for prescriptions
}
```

### In Your Midnight Context

```javascript
// Your test adds authentication relationship
sim.applyOperation(
  OperationBuilder.addVerificationMethodRelation({
    relation: VerificationMethodRelation.Authentication,
    methodId: "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453#keys-1"
  })
);
```

This tells the Midnight network: "This specific key can be used to prove ownership of this DID."

---

## 6. `assertionMethod` - Making Credible Claims

### What It Is

```json
{
  "assertionMethod": [
    "did:midnight:university#credential-signing-key"
  ]
}
```

### Fundamental Purpose

**Problem**: How do we know who can make trustworthy claims (issue credentials) on behalf of this identity?

**Solution**: `assertionMethod` authorizes specific keys for creating verifiable claims.

### Real-World Example: University Diploma

#### The Process

```javascript
// 1. University creates diploma credential
const diploma = {
  "@context": ["https://www.w3.org/2018/credentials/v1"],
  "type": ["VerifiableCredential", "UniversityDegreeCredential"],
  "issuer": "did:midnight:university-of-example",
  "credentialSubject": {
    "id": "did:midnight:alice", 
    "degree": {
      "type": "Bachelor of Science",
      "name": "Computer Science"
    }
  }
};

// 2. University signs with assertion method key (NOT authentication key!)
const universityDID = await resolveDID("did:midnight:university-of-example");
const signingKey = universityDID.verificationMethod.find(
  vm => universityDID.assertionMethod.includes(vm.id)  // Must be assertion-authorized
);

const signature = sign(diploma, universityPrivateKeys.credentialSigning);

const verifiableCredential = {
  ...diploma,
  "proof": {
    "type": "Ed25519Signature2020",
    "verificationMethod": signingKey.id,
    "proofPurpose": "assertionMethod",  // Explicitly states why this key was used
    "proofValue": signature
  }
};
```

#### Employer Verification

```javascript
// 3. Employer verifies the diploma
const issuerDID = await resolveDID(verifiableCredential.issuer);

// Key check: Is this key authorized for assertions?
const canIssueCredentials = issuerDID.assertionMethod.includes(
  verifiableCredential.proof.verificationMethod
);

if (!canIssueCredentials) {
  throw new Error("University used unauthorized key for credential issuance!");
}

// Cryptographic check: Is the signature valid?
const isValidSignature = verify(
  verifiableCredential.proof.proofValue,
  diploma, 
  signingKey.publicKeyMultibase
);
```

### Why Separate from Authentication?

```json
{
  "verificationMethod": [
    {
      "id": "#daily-login",          // University staff daily authentication
      "type": "Ed25519VerificationKey2020"
    },
    {
      "id": "#diploma-signing",      // Official credential issuance  
      "type": "Ed25519VerificationKey2020"
    }
  ],
  "authentication": ["#daily-login"],     // Staff can log in to systems
  "assertionMethod": ["#diploma-signing"] // Only this key creates valid diplomas
}
```

**Security benefits**:

- **Higher security** for assertion keys (HSM, offline storage)
- **Legal protection** (only authorized keys create legally binding credentials)
- **Audit trail** (can track all credential issuance separately)

### In Your Midnight Implementation

If you extended your test to include credential issuance:

```javascript
sim.applyOperation(
  OperationBuilder.addVerificationMethodRelation({
    relation: VerificationMethodRelation.AssertionMethod,
    methodId: "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453#keys-1"
  })
);
```

This would authorize your Midnames DID to issue verifiable credentials.

---

## 7. `keyAgreement` - Private Communication

### What It Is

```json
{
  "keyAgreement": [
    "did:midnight:alice#encryption-key"
  ]
}
```

### Fundamental Purpose

**Problem**: How do two parties establish encrypted communication without meeting in person or using a central server?

**Solution**: `keyAgreement` enables cryptographic key exchange for end-to-end encryption.

### Real-World Example: Secure Medical Communication

#### The Scenario

Dr. Chen needs to send Alice's test results securely - no one else should be able to read them.

#### The Process

```javascript
// 1. Dr. Chen wants to send encrypted message to Alice
const message = {
  bloodPressure: "120/80",
  cholesterol: "Normal", 
  recommendation: "Continue current medication"
};

// 2. Dr. Chen resolves Alice's DID to get her encryption key
const aliceDID = await resolveDID("did:midnight:alice");
const aliceEncryptionKey = aliceDID.verificationMethod.find(
  vm => aliceDID.keyAgreement.includes(vm.id)  // Find key authorized for encryption
);

// 3. Cryptographic key agreement (ECDH)
const sharedSecret = keyAgreement(
  drChenPrivateKeys.encryption,    // Dr. Chen's private key
  aliceEncryptionKey.publicKeyMultibase  // Alice's public key  
);

// 4. Derive encryption key from shared secret
const encryptionKey = hkdf(sharedSecret, "medical-results-v1");

// 5. Encrypt the message
const encryptedMessage = encrypt(message, encryptionKey);

// 6. Alice decrypts (she can derive same shared secret)
const aliceSharedSecret = keyAgreement(
  alicePrivateKeys.encryption,     // Alice's private key
  drChenEncryptionKey.publicKeyMultibase  // Dr. Chen's public key
);
const aliceDecryptionKey = hkdf(aliceSharedSecret, "medical-results-v1");
const decryptedMessage = decrypt(encryptedMessage, aliceDecryptionKey);
```

### Why Different from Signing Keys?

**Different cryptographic primitives**:

```json
{
  "verificationMethod": [
    {
      "id": "#signing-key",
      "type": "Ed25519VerificationKey2020"    // For signatures (discrete log)
    },
    {
      "id": "#encryption-key", 
      "type": "X25519KeyAgreementKey2020"     // For encryption (elliptic curve DH)
    }
  ],
  "authentication": ["#signing-key"],   // Ed25519 for authentication
  "keyAgreement": ["#encryption-key"]   // X25519 for encryption
}
```

### In DIDComm Protocol

```javascript
// Secure messaging between DIDs
const didcommMessage = {
  "type": "https://didcomm.org/basicmessage/2.0/message",
  "from": "did:midnight:dr-chen",
  "to": ["did:midnight:alice"],
  "body": {
    "content": "Your test results are ready for review"
  }
};

// DIDComm automatically uses keyAgreement keys for encryption
const encryptedEnvelope = await didcomm.packEncrypted(
  didcommMessage,
  aliceDID.keyAgreement[0],  // Alice's encryption key
  drChenDID.keyAgreement[0]  // Dr. Chen's encryption key
);
```

---

## 8. `capabilityInvocation` - Executive Authority

### What It Is

```json
{
  "capabilityInvocation": [
    "did:midnight:ceo#admin-key"
  ]
}
```

### Fundamental Purpose

**Problem**: How do we authorize high-privilege operations that require executive authority?

**Solution**: `capabilityInvocation` designates keys that can execute powerful/restricted operations.

### Real-World Example: Corporate Authorization

#### The Scenario

Alice (as CEO) needs to authorize a major financial transaction through the company's smart contract.

#### The Setup

```json
{
  "id": "did:midnight:acme-corp",
  "verificationMethod": [
    {
      "id": "#daily-operations",       // Regular business operations
      "type": "Ed25519VerificationKey2020"
    },
    {
      "id": "#executive-authority",    // High-stakes decisions
      "type": "Ed25519VerificationKey2020"  
    }
  ],
  "authentication": ["#daily-operations"],      // Staff can authenticate
  "capabilityInvocation": ["#executive-authority"]  // Only CEO can invoke major capabilities
}
```

#### The Process

```javascript
// 1. Company smart contract requires capability invocation signature
const majorTransaction = {
  type: "TransferFunds",
  amount: "1000000 USD",
  recipient: "did:midnight:partner-company",
  purpose: "Acquisition payment"
};

// 2. Alice signs with capability invocation key
const authorization = {
  invoker: "did:midnight:acme-corp",
  capability: majorTransaction,
  timestamp: new Date().toISOString()
};

const signature = sign(authorization, alicePrivateKeys.executiveAuthority);

// 3. Smart contract verifies before execution
const companvDID = await resolveDID("did:midnight:acme-corp");
const canInvoke = companyDID.capabilityInvocation.includes(
  authorization.proof.verificationMethod
);

if (!canInvoke) {
  throw new Error("Unauthorized: Key cannot invoke this capability");
}

// 4. Execute the transaction
await executeTransaction(majorTransaction);
```

### Typical Use Cases

- **Smart contract interactions** (DeFi, DAOs)
- **Administrative system access** (user management, system configuration)
- **Legal document signing** (contracts, agreements)
- **Emergency procedures** (system shutdowns, security responses)

### In Your Midnight Context

```javascript
sim.applyOperation(
  OperationBuilder.addVerificationMethodRelation({
    relation: VerificationMethodRelation.CapabilityInvocation,
    methodId: "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453#keys-1"
  })
);
```

This would authorize your Midnames DID to invoke capabilities (possibly on Midnight smart contracts).

---

## 9. `capabilityDelegation` - Granting Authority to Others

### What It Is

```json
{
  "capabilityDelegation": [
    "did:midnight:ceo#delegation-key"
  ]
}
```

### Fundamental Purpose

**Problem**: How do we temporarily or conditionally grant authority to others without sharing private keys?

**Solution**: `capabilityDelegation` authorizes keys that can create delegation credentials.

### Real-World Example: Medical Authority Delegation

#### The Scenario

Dr. Chen (attending physician) delegates prescription authority to Dr. Rodriguez (resident) for weekend coverage.

#### Creating the Delegation

```javascript
// 1. Dr. Chen creates delegation credential
const delegation = {
  "@context": ["https://www.w3.org/2018/credentials/v1"],
  "type": ["VerifiableCredential", "DelegationCredential"],
  "issuer": "did:midnight:dr-chen",
  "credentialSubject": {
    "id": "did:midnight:dr-rodriguez",
    "delegatedCapability": {
      "type": "PrescriptionAuthority",
      "constraints": {
        "validFrom": "2024-02-10T18:00:00Z",
        "validUntil": "2024-02-12T08:00:00Z", 
        "medicationTypes": ["antibiotics", "pain-management"],
        "maxDosage": "standard-adult-dosing",
        "requiredSupervision": true
      }
    }
  }
};

// 2. Dr. Chen signs with delegation authority key (NOT regular signing key)
const drChenDID = await resolveDID("did:midnight:dr-chen");
const delegationKey = drChenDID.verificationMethod.find(
  vm => drChenDID.capabilityDelegation.includes(vm.id)
);

const signature = sign(delegation, drChenPrivateKeys.delegationAuthority);

const delegationCredential = {
  ...delegation,
  "proof": {
    "type": "Ed25519Signature2020",
    "verificationMethod": delegationKey.id,
    "proofPurpose": "capabilityDelegation",  // Explicitly delegation
    "proofValue": signature
  }
};
```

#### Using the Delegation

```javascript
// 3. Dr. Rodriguez prescribes medication using delegation
const prescription = {
  patient: "did:midnight:patient-smith",
  medication: "Amoxicillin 500mg",
  dosage: "3 times daily for 7 days"
};

// 4. Dr. Rodriguez creates prescription + includes delegation proof
const prescriptionCredential = {
  "@context": ["https://www.w3.org/2018/credentials/v1"],
  "type": ["VerifiableCredential", "PrescriptionCredential"],
  "issuer": "did:midnight:dr-rodriguez",  // Rodriguez is issuer
  "credentialSubject": prescription,
  "delegationChain": [delegationCredential]  // Proves authority comes from Dr. Chen
};

// 5. Pharmacy verifies delegation chain
const isValidDelegation = await verifyDelegationChain([
  delegationCredential,  // Dr. Chen → Dr. Rodriguez
  prescriptionCredential // Dr. Rodriguez → Prescription
]);
```

### Why Separate from Other Keys?

**Delegation is a powerful and dangerous capability**:

```json
{
  "verificationMethod": [
    {
      "id": "#daily-work",           // Regular medical practice
      "type": "Ed25519VerificationKey2020"
    },
    {
      "id": "#prescription-signing", // Creating prescriptions
      "type": "Ed25519VerificationKey2020"
    },
    {
      "id": "#authority-delegation", // Granting powers to others
      "type": "Ed25519VerificationKey2020"  
    }
  ],
  "authentication": ["#daily-work"],
  "assertionMethod": ["#prescription-signing"], 
  "capabilityDelegation": ["#authority-delegation"]  // Highest security level
}
```

**Security considerations**:

- **Highest protection** (HSM, multi-signature, time locks)
- **Audit trail** (all delegations logged and monitored)
- **Limited scope** (principle of least privilege)

---

## 10. `service` - How to Interact with This Identity

### What It Is

```json
{
  "service": [
    {
      "id": "did:midnight:alice#messaging",
      "type": "DIDCommMessaging",
      "serviceEndpoint": "https://alice.midnight.network/didcomm"
    },
    {
      "id": "did:midnight:alice#website", 
      "type": "LinkedDomains",
      "serviceEndpoint": "https://alice.example.com"
    }
  ]
}
```

### Fundamental Purpose

**Problem**: I have someone's DID, but how do I actually communicate with them or access their services?

**Solution**: `service` provides **contact information and interaction methods** for the DID.

### Real-World Example: Professional Services

#### Dr. Chen's Complete Service Endpoints

```json
{
  "service": [
    {
      "id": "did:midnight:dr-chen#secure-messaging",
      "type": "DIDCommMessaging", 
      "serviceEndpoint": "https://medcenter.org/didcomm/dr-chen"
    },
    {
      "id": "did:midnight:dr-chen#appointment-booking",
      "type": "HealthcareAppointmentAPI",
      "serviceEndpoint": "https://medcenter.org/api/appointments/dr-chen"
    },
    {
      "id": "did:midnight:dr-chen#credential-status",
      "type": "CredentialStatusList2021", 
      "serviceEndpoint": "https://medcenter.org/credentials/status"
    },
    {
      "id": "did:midnight:dr-chen#professional-website",
      "type": "LinkedDomains",
      "serviceEndpoint": "https://dr-sarah-chen.com"
    }
  ]
}
```

#### How Others Use These Services

```javascript
// 1. Alice wants to send Dr. Chen a secure message
const drChenDID = await resolveDID("did:midnight:dr-chen");
const messagingService = drChenDID.service.find(
  s => s.type === "DIDCommMessaging"
);

const encryptedMessage = await didcomm.packEncrypted(
  message,
  drChenDID.keyAgreement[0],  // Dr. Chen's encryption key
  aliceDID.keyAgreement[0]    // Alice's encryption key  
);

await fetch(messagingService.serviceEndpoint, {
  method: 'POST',
  body: encryptedMessage
});

// 2. Insurance company checks credential status
const statusService = drChenDID.service.find(
  s => s.type === "CredentialStatusList2021"
);

const credentialStatus = await fetch(
  `${statusService.serviceEndpoint}/${credentialId}`
);

// 3. Patient verifies Dr. Chen's website
const websiteService = drChenDID.service.find(
  s => s.type === "LinkedDomains"
);

// Check that dr-sarah-chen.com links back to did:midnight:dr-chen
const domainVerification = await verifyLinkedDomain(
  websiteService.serviceEndpoint,
  "did:midnight:dr-chen"
);
```

### Service Types in Practice

#### Communication Services

```json
{
  "type": "DIDCommMessaging",           // Encrypted P2P messaging
  "serviceEndpoint": "https://..."
}
```

#### API Services

```json
{
  "type": "HealthcareAPI",              // Domain-specific APIs
  "serviceEndpoint": "https://api.../patient-records"
}
```

#### Credential Services

```json
{
  "type": "CredentialRepository",       // Where to find issued credentials
  "serviceEndpoint": "https://credentials.../search"
}
```

#### Identity Verification

```json
{
  "type": "LinkedDomains",              // Prove control of web domains
  "serviceEndpoint": ["https://alice.com", "https://alice.org"]
}
```

### In Your Midnight Implementation

Your test includes a service:

```javascript
createService({
  id: "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453#some-service",
  type: "SomeServiceType", 
  serviceEndpoint: "Some URL"
})
```

In a real implementation, this might be:

```javascript
createService({
  id: "did:midnight:d36d6f76-e463-4e48-a97e-908edaee6453#midnight-api",
  type: "MidnightBlockchainAPI",
  serviceEndpoint: "https://midnight.network/api/v1/did/d36d6f76-e463-4e48-a97e-908edaee6453"
})
```

---

## 11. `alsoKnownAs` - Identity Aliases & Migration

### What It Is

```json
{
  "id": "did:midnight:alice",
  "alsoKnownAs": [
    "did:web:alice.com",
    "did:key:z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH"
  ]
}
```

### Fundamental Purpose

**Problem**: What happens when someone needs to migrate between DID methods or maintain multiple identities?

**Solution**: `alsoKnownAs` creates **verifiable links between different identities**.

### Real-World Example: Identity Migration

#### The Scenario

Alice starts with a simple `did:key` (just a cryptographic key), then migrates to `did:midnight` (full blockchain features), but wants to maintain continuity.

#### Migration Process

```javascript
// 1. Alice's original identity
const oldDID = "did:key:z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH";

// 2. Alice creates new Midnight DID
const newDID = "did:midnight:alice";

// 3. Alice links them in her new DID Document
{
  "id": "did:midnight:alice",
  "alsoKnownAs": [
    "did:key:z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH"
  ],
  // ... verification methods prove she controls both
}

// 4. Others can verify the connection
const aliceDID = await resolveDID("did:midnight:alice");
const isLinked = aliceDID.alsoKnownAs.includes(
  "did:key:z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH"
);

// 5. Credentials issued to old DID still valid for new DID
const oldCredential = {
  "credentialSubject": {
    "id": "did:key:z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH"
  }
};

// Alice can prove this credential applies to her new DID
```

---

## Summary: How DID Fields Work Together

### The Complete Picture

```json
{
  "@context": "Translation dictionary - how to interpret everything",
  "id": "Global unique address - who this document describes", 
  "controller": "Who can update this document",
  "alsoKnownAs": "Other identities for the same entity",
  
  "verificationMethod": "Cryptographic tools available",
  "authentication": "Keys that prove ownership",
  "assertionMethod": "Keys that can make claims", 
  "keyAgreement": "Keys for encrypted communication",
  "capabilityInvocation": "Keys for high-privilege operations",
  "capabilityDelegation": "Keys that can grant authority to others",
  
  "service": "How to interact with this identity"
}
```

### In Your Midnight Implementation

Your blockchain DID enables:

- **Identity ownership** (authentication keys)
- **Credential issuance** (assertion method keys)
- **Private communication** (key agreement)
- **Smart contract interaction** (capability invocation)
- **Authority delegation** (capability delegation)
- **Service discovery** (service endpoints)

Each field serves a specific purpose in creating a **complete digital identity infrastructure** that's both secure and interoperable across different systems and use cases.