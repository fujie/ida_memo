# Positioning Identity Proofing Extensions in the Identity Assurance Architecture

## A Proposal to Separate Proofing Semantics from OIDC Claims Registration and Protocol Bindings

## 1. Executive Summary

The digital identity community is currently discussing several specifications related to identity proofing, identity assurance, digital credentials, and the use of mobile driving licences or other high-assurance credentials for onboarding and verification.

These efforts are valuable and timely. However, there is a risk that different architectural layers are being conflated under broad terms such as “identity verification” or “identity proofing.”

This paper argues that **identity proofing semantics should not be defined as an extension to OpenID Connect for Identity Assurance claims registration**.

Instead, identity proofing-related concepts, values, evidence metadata, issuer vetting information, and presentation security metadata should be defined as a **protocol-independent and format-agnostic vocabulary and evidence model**.

OpenID Connect for Identity Assurance, JWT claims registration, CWT claims registration, mdoc namespaces, SD-JWT VC, W3C Verifiable Credentials, OpenID for Verifiable Presentations, and HAIP should then define explicit bindings to that common semantic model.

The core proposal is:

> Proofing semantics should be standardized once, independently of transport and credential format, and then explicitly bound to OIDC, JWT, CWT, mdoc, VC, and presentation protocols through separate profiles.

## 2. Background

There are multiple ongoing efforts related to identity proofing and assurance. Examples include:

- NIST SP 800-63A, which defines identity proofing and enrollment requirements.
- NIST SP 1800-42, which explores the use of mobile driving licences for customer identification in the financial sector.
- ISO/IEC 18013-5 and ISO/IEC 18013-7, which define mobile driving licence data models and presentation mechanisms.
- OpenID Connect for Identity Assurance, which defines how verified claims and assurance metadata are delivered to relying parties.
- OpenID Identity Assurance Schema Definition, which defines the reusable `verified_claims` schema.
- OpenID Connect for Identity Assurance Claims Registration, which registers JWT claims for natural-person end-user attributes.
- OpenID for Verifiable Presentations and HAIP, which support high-assurance credential presentation.
- The currently proposed Identity Proofing Extension, which aims to express identity proofing-related information and cryptographic evidence.

These specifications address related but different parts of the overall identity lifecycle.

The challenge is that some discussions use the term “identity verification” to refer to all of the following:

- validating an identity document or credential;
- verifying a digital credential signature;
- binding a credential subject to the presenter;
- performing identity proofing or customer identification;
- representing the result of identity proofing;
- delivering verified claims to a relying party;
- enabling the relying party to make a risk or compliance decision.

These are distinct processes. Treating them as one layer creates confusion about scope, responsibility, and interoperability.

## 3. Problem Statement

The currently proposed Identity Proofing Extension addresses an important problem: relying parties often need more than a simple assertion that a credential or claim is valid.

They may need to understand:

- how the credential subject was identity proofed at issuance time;
- what identity evidence was used;
- whether the proofing was in-person, remote, supervised, or unsupervised;
- what trust framework or regulatory context applied;
- what level of issuer vetting was performed;
- whether presentation-time cryptographic evidence was preserved;
- whether a translation service or intermediary verifier was involved;
- whether the relying party can retain cryptographic evidence for audit or non-repudiation purposes.

These are real and important requirements.

However, defining these concepts as an extension to OpenID Connect for Identity Assurance Claims Registration is architecturally problematic.

The main issue is that **claims registration is not the right layer for defining proofing semantics**.

Claims registration is concerned with registering claim names, especially JWT claims. Identity proofing semantics, by contrast, should be reusable across different credential formats, protocols, and transports.

If proofing semantics are defined primarily as OIDC or JWT claims, they may become unnecessarily coupled to one delivery mechanism. This would make them harder to reuse in mdoc, CWT, SD-JWT VC, W3C VC, proximity presentation, OpenID for Verifiable Presentations, HAIP, and other future ecosystems.

## 4. Architectural Principle

This paper proposes the following architectural principle:

> Identity proofing semantics should be independent of delivery protocols, token formats, and credential formats.

A proofing vocabulary should define the meaning of concepts such as:

- proofing level;
- evidence type;
- evidence validation method;
- presence method;
- issuer vetting context;
- trust framework;
- regulatory context;
- presentation security evidence;
- cryptographic pass-through evidence;
- translation or intermediary attestation.

These concepts should have stable semantics regardless of whether they are encoded in:

- a JWT;
- a CWT;
- an mdoc namespace;
- an SD-JWT VC;
- a W3C Verifiable Credential;
- an OpenID Connect ID Token;
- a UserInfo response;
- an OpenID for Verifiable Presentations response;
- an ISO/IEC 18013-7 online presentation.

The semantic layer should be defined once. Protocol-specific and format-specific specifications should only define bindings to that layer.

## 5. Layered Model

The proposed architecture separates the overall ecosystem into the following layers.

```text
┌──────────────────────────────────────────────┐
│  1. Credential / Evidence Issuance Layer       │
│                                              │
│  Examples:                                   │
│  - mDL / mdoc                                │
│  - SD-JWT VC                                 │
│  - W3C Verifiable Credential                 │
│  - passport-derived credential               │
│  - national identity credential              │
│                                              │
│  Main concern:                               │
│  - issuing credentials or evidence           │
│  - binding credentials to subjects           │
│  - performing issuer-side vetting            │
└──────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────┐
│  2. Identity Proofing Vocabulary Layer         │
│                                              │
│  Examples of concepts:                       │
│  - proofing level                            │
│  - evidence type                             │
│  - validation method                         │
│  - presence method                           │
│  - issuer vetting                            │
│  - regulatory context                        │
│  - trust framework                           │
│  - presentation security metadata            │
│                                              │
│  Proposed specification:                     │
│  - OpenID Identity Proofing Vocabulary        │
│    and Evidence Model                        │
└──────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────┐
│  3. Assurance Representation Layer            │
│                                              │
│  Examples:                                   │
│  - verified_claims                           │
│  - verification metadata                     │
│  - evidence metadata                         │
│  - assurance metadata                        │
│                                              │
│  Relevant specification:                     │
│  - OpenID Identity Assurance Schema           │
│    Definition                                │
└──────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────┐
│  4. Binding Layer                             │
│                                              │
│  Examples:                                   │
│  - JWT binding                               │
│  - CWT binding                               │
│  - mdoc namespace binding                    │
│  - SD-JWT VC binding                         │
│  - W3C VC binding                            │
│  - OIDC4IDA binding                          │
│  - OID4VP / HAIP binding                     │
└──────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────┐
│  5. Delivery / Presentation Layer             │
│                                              │
│  Examples:                                   │
│  - OpenID Connect ID Token                   │
│  - UserInfo response                         │
│  - OpenID for Verifiable Presentations        │
│  - HAIP presentation                         │
│  - ISO/IEC 18013-7 online presentation        │
│  - proximity presentation                    │
└──────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────┐
│  6. RP Reliance / Risk Decision Layer          │
│                                              │
│  Examples:                                   │
│  - accept / reject decision                  │
│  - step-up decision                          │
│  - compliance decision                       │
│  - risk-based decision                       │
│  - audit and evidence retention              │
└──────────────────────────────────────────────┘
```

This model separates the meaning of proofing-related information from how that information is represented and transported.

## 6. Role of Existing Specifications

### 6.1 OpenID Identity Assurance Schema Definition

The OpenID Identity Assurance Schema Definition defines the `verified_claims` structure and related assurance metadata.

It should be understood as an **assurance representation schema**.

It is not primarily a transport protocol. It is also not the place to define every possible identity proofing concept, issuer vetting value, cryptographic pass-through receipt, or credential-format-specific mapping.

The schema may reference an independent proofing vocabulary, but it should not be overloaded with defining the full proofing semantic model.

### 6.2 OpenID Connect for Identity Assurance

OpenID Connect for Identity Assurance defines how verified claims and assurance metadata can be requested and delivered using OpenID Connect mechanisms.

It should be understood as a **delivery protocol binding**.

It is a highly important binding, but it is not the semantic layer itself.

OIDC4IDA should be able to carry proofing-related information defined elsewhere, but the proofing vocabulary should not be defined only in terms of OIDC delivery.

### 6.3 OpenID Connect for Identity Assurance Claims Registration

The Claims Registration specification registers JWT claims related to natural-person end-user attributes.

It should be understood as a **JWT claim registration specification**.

This is a narrow and important role. However, it should not become the registry for all identity proofing process metadata, credential issuance metadata, presentation security evidence, CWT claims, mdoc namespaces, or VC-specific terms.

The following should not be conflated:

- natural-person end-user attributes;
- identity proofing process metadata;
- credential issuance evidence;
- cryptographic presentation evidence;
- translation or intermediary attestation;
- protocol-specific delivery syntax.

These concepts belong to different architectural layers.

### 6.4 Proposed Identity Proofing Extension

The proposed Identity Proofing Extension addresses requirements that are broader than OIDC claims registration.

It appears to cover:

- identity proofing metadata;
- issuer vetting metadata;
- proofing claims and values;
- evidence-related information;
- cryptographic pass-through evidence;
- JWT and CWT claim considerations;
- possible mappings to different credential ecosystems.

These are not merely extensions to OIDC claims. They are components of a broader proofing vocabulary and evidence model.

Therefore, this work should be positioned as an independent specification, not as an extension to the OIDC4IDA Claims Registration specification.

## 7. Why Claims Registration Is the Wrong Primary Layer

### 7.1 It Creates a Layering Problem

Claims registration is concerned with registering names and claims for use in a particular token or assertion ecosystem.

Identity proofing semantics are broader. They describe what happened during proofing, issuance, presentation, or verification.

If proofing semantics are defined inside a claims registration specification, the claims registry becomes responsible for defining process semantics, evidence semantics, and possibly cryptographic evidence semantics. This creates a layering problem.

### 7.2 It Makes the Vocabulary Appear OIDC- or JWT-Centric

Digital identity ecosystems are not limited to OpenID Connect or JWT.

High-assurance credentials may be represented as:

- mdoc;
- CWT;
- SD-JWT VC;
- W3C VC;
- JSON-LD credentials;
- JWT-based credentials;
- CBOR-based credentials;
- future credential formats.

If the vocabulary is primarily defined as an OIDC or JWT extension, implementers in other ecosystems may view it as protocol-specific rather than reusable.

### 7.3 It Mixes End-User Claims with Process Metadata

Claims such as name, birthdate, address, or nationality describe the person.

Proofing metadata describes the process by which the person, evidence, credential, or claim was evaluated.

For example:

- `given_name` is an end-user attribute.
- `birthdate` is an end-user attribute.
- `evidence_type` is proofing metadata.
- `validation_method` is proofing metadata.
- `presence_method` is proofing metadata.
- `issuer_vetting_context` is issuer metadata.
- `cryptographic_receipt` is presentation or evidence metadata.

These should not be treated as the same class of information.

### 7.4 It Mixes Issuance-Time and Presentation-Time Concepts

Identity proofing often occurs at issuance or enrollment time.

Credential verification and holder binding occur at presentation time.

Assurance delivery may occur later through an identity provider, claim provider, or authorization server.

Relying party risk decisions happen after receipt.

These stages involve different actors and responsibilities:

| Stage | Typical Actors | Main Responsibility |
|---|---|---|
| Issuance / Enrollment | Issuer, CSP, proofing provider | Proof the subject and issue a credential |
| Presentation | Wallet, holder, verifier | Present credential or claims |
| Credential Verification | Verifier, RP | Validate signature, issuer, status, freshness |
| Assurance Delivery | OP, claim provider, AS | Deliver verified claims and metadata |
| Reliance Decision | RP | Decide whether to accept, reject, or step up |

A claims registration specification is not the right place to combine all of these concerns.

### 7.5 It Mixes Proofing Assurance and Cryptographic Evidence

Proofing assurance answers the question:

> How was the subject identity established?

Cryptographic evidence answers the question:

> How can the relying party verify that this data, presentation, or transformation has cryptographic integrity?

Both are important, but they are different.

They may be included in the same overall evidence model, but they should be separated conceptually and structurally.

## 8. Proposed Specification Split

This paper proposes the following specification structure.

```text
A. OpenID Identity Proofing Vocabulary and Evidence Model
   - Protocol-independent
   - Format-agnostic
   - Defines proofing semantics, values, evidence types,
     methods, levels, issuer vetting, regulatory context,
     and presentation security evidence
   - Does not define OIDC delivery, JWT-only claims,
     mdoc encoding, or VC-specific encoding

B. OpenID Identity Assurance Schema Definition
   - Defines the verified_claims structure
   - Defines how assurance metadata is represented
   - May reference the vocabulary defined in A

C. OpenID Connect for Identity Assurance
   - Defines how verified_claims are requested and delivered
     over OpenID Connect
   - May carry values defined in A using the schema defined in B

D. OpenID Connect for Identity Assurance Claims Registration
   - Registers JWT claims for natural-person end-user attributes
   - May register only those vocabulary-derived claims that are
     truly appropriate as JWT end-user claims
   - Should not become the registry for all proofing process metadata

E. Format and Protocol Bindings
   - JWT binding
   - CWT binding
   - mdoc namespace binding
   - SD-JWT VC binding
   - W3C VC binding
   - OIDC4IDA binding
   - OID4VP / HAIP binding
```

This structure preserves a clean separation between semantics, representation, registration, and delivery.

## 9. Proposed Scope for the Independent Specification

The proposed independent specification could be titled:

> OpenID Identity Proofing Vocabulary and Evidence Model 1.0

The scope could be defined as follows:

```text
This specification defines a protocol-independent and format-agnostic
vocabulary, value sets, and evidence model for representing identity
proofing, issuer vetting, and related presentation security metadata
associated with digital identity credentials and assured identity claims.

This specification does not define a transport protocol, an OpenID Connect
request or response mechanism, a JWT-only claims registration profile,
a credential presentation protocol, or a credential format. Such
protocol-specific and format-specific mappings are defined by separate
binding profiles.
```

## 10. Proposed Out-of-Scope Items

The independent vocabulary specification should explicitly exclude the following:

- OpenID Connect request and response parameters;
- ID Token and UserInfo delivery rules;
- JWT Claims Registry registration procedures;
- CWT Claims Registry registration procedures;
- mdoc namespace encoding details;
- SD-JWT VC encoding details;
- W3C VC encoding details;
- OpenID for Verifiable Presentations request syntax;
- HAIP request and response syntax;
- ISO/IEC 18013-7 transport details;
- specific biometric or liveness detection algorithms;
- legal determination of KYC compliance;
- relying party risk policy.

These items should be addressed by separate binding profiles, sector profiles, implementation guides, or regulatory guidance.

## 11. Binding Profiles

Once the independent vocabulary and evidence model is defined, separate binding profiles can define how it is used in different ecosystems.

### 11.1 OIDC4IDA Binding

Defines how proofing vocabulary values are represented inside `verified_claims`, `verification`, and `evidence`, and how they are requested and delivered through OpenID Connect for Identity Assurance.

### 11.2 JWT Claims Binding

Defines which vocabulary terms, if any, should be registered as JWT claims.

This should be limited to terms that are genuinely suitable as JWT claims. The JWT registration should be a binding, not the root definition of the vocabulary.

### 11.3 CWT Binding

Defines how the same vocabulary is represented in CBOR Web Tokens.

### 11.4 mdoc Namespace Binding

Defines how the vocabulary maps to mdoc namespaces and ISO/IEC 18013-related structures.

### 11.5 SD-JWT VC Binding

Defines how the vocabulary is represented in SD-JWT VC claims, disclosures, and related metadata.

### 11.6 W3C VC Binding

Defines how the vocabulary is represented in W3C Verifiable Credentials, including possible mapping to `credentialSubject`, evidence, terms of use, credential status, or other metadata structures.

### 11.7 OID4VP / HAIP Binding

Defines how a verifier requests proofing-related information and presentation security evidence through OpenID for Verifiable Presentations or HAIP.

## 12. Editorial Recommendations

### 12.1 Do Not Make Claims Registration the Main Specification

JWT and CWT claims registration should be treated as a binding or appendix, not as the main body of the identity proofing work.

The main specification should define semantics, not token-specific claim names.

### 12.2 Avoid OIDC-Specific Assumptions in the Core Vocabulary

The core vocabulary should not assume ID Tokens, UserInfo responses, OAuth flows, or OpenID Connect terminology.

OIDC4IDA should be treated as one binding among several.

### 12.3 Separate Subject Attributes from Process Metadata

Subject attributes and process metadata should be clearly separated.

Examples of subject attributes:

- name;
- birthdate;
- address;
- nationality;
- document number.

Examples of process metadata:

- proofing method;
- evidence validation method;
- presence method;
- proofing level;
- trust framework;
- issuer vetting context;
- cryptographic evidence;
- presentation freshness;
- translation attestation.

### 12.4 Separate Proofing Metadata from Cryptographic Evidence

Proofing metadata and cryptographic evidence should be modeled separately.

Proofing metadata describes how identity was established.

Cryptographic evidence describes how a presentation, assertion, transformation, or pass-through process can be verified cryptographically.

### 12.5 Make Bindings Explicit

The core specification should include language such as:

```text
This specification defines vocabulary and semantics.
Protocol-specific and format-specific bindings are defined separately.
```

This would help avoid future confusion.

## 13. Suggested Revised Positioning of the Current Work

The current Identity Proofing Extension should be repositioned as follows:

```text
Current framing:
- Extension to OpenID Connect for Identity Assurance claims

Suggested framing:
- Independent proofing vocabulary and evidence model
- Referenced by OpenID Identity Assurance Schema Definition
- Carried by OIDC4IDA as one possible delivery mechanism
- Bound to JWT, CWT, mdoc, SD-JWT VC, W3C VC, OID4VP, and HAIP
  through separate binding profiles
```

This positioning preserves the value of the proposal while avoiding unnecessary coupling to OIDC claims registration.

## 14. Conclusion

The need for a common identity proofing vocabulary and evidence model is clear.

Relying parties increasingly need to understand not only whether a credential or claim is valid, but also how the subject was proofed, what evidence was used, how that evidence was validated, what trust framework applied, and what cryptographic evidence supports the presentation or transformation of the data.

However, this semantic model should not be defined as an extension to OpenID Connect for Identity Assurance Claims Registration.

Claims registration is a token-specific and registry-specific activity. It is not the right architectural layer for defining cross-format identity proofing semantics.

The proposed Identity Proofing Extension should therefore be reframed as an independent specification:

> OpenID Identity Proofing Vocabulary and Evidence Model 1.0

This specification should define protocol-independent and format-agnostic proofing semantics, value sets, and evidence structures. OIDC4IDA, JWT, CWT, mdoc, SD-JWT VC, W3C VC, OID4VP, HAIP, and other ecosystems should then define explicit bindings to that model.

This approach would provide a cleaner architecture, better interoperability, and clearer responsibilities across the identity assurance ecosystem.

The final design principle can be summarized as follows:

> Define proofing semantics once. Bind them explicitly to each protocol and credential format. Do not make claims registration the semantic root of identity proofing.
