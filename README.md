# Quantum Readiness for Filecoin

**Researching, benchmarking and prototyping Filecoin's transition towards post-quantum cryptography.**

[![Status](https://img.shields.io/badge/Status-Research%20%26%20Development-blue)]()
[![Ecosystem](https://img.shields.io/badge/Ecosystem-Filecoin-0090FF)]()
[![Focus](https://img.shields.io/badge/Focus-Post--Quantum%20Cryptography-purple)]()
[![Contributions](https://img.shields.io/badge/Contributions-Welcome-brightgreen)]()

## Overview

Quantum computing presents a long-term challenge to the cryptographic foundations of blockchain networks and decentralised infrastructure. Filecoin relies on a combination of cryptographic primitives, including BLS signatures and pairings, Groth16 proofs, Poseidon, ECDSA, and the Blake, SHA and Keccak hash families. Understanding their long-term security and migration options is important to the resilience of the network.

**Quantum Readiness for Filecoin** is an open, volunteer-driven research and engineering initiative to assess the quantum resilience of Filecoin's cryptographic infrastructure and identify practical migration pathways.

The initiative combines protocol and implementation research with performance benchmarking and prototyping. Its intended outputs are a comprehensive technical report, a working prototype of a promising change, and a prioritised roadmap that accounts for security, compatibility, performance and network economics.

This work builds on existing research and ecosystem discussions. It is intended to complement, not duplicate, ongoing efforts in Filecoin, IPFS, libp2p and multiformats.

## Why start now?

A relevant near-term concern is **store-now, decrypt-later (SNDL)**: an adversary may capture encrypted traffic today and retain it for decryption if sufficiently capable quantum computers become available in the future. This makes the evaluation of connection-layer confidentiality and forward secrecy important well before large-scale fault-tolerant quantum computers exist.

A post-quantum transition also takes time. Large public and private swarms, long-lived identities, infrastructure operators and downstream applications may need multi-year upgrade lead time. The goal should therefore be to make opt-in post-quantum capabilities available and interoperable well ahead of any forced migration.

The initiative does **not** assume that Filecoin should immediately change its default key type. The objective is to evaluate and enable well-considered, opt-in post-quantum support while preserving compatibility and giving the ecosystem time to plan.

## Objectives

1. **Cryptographic security assessment:** Map the cryptographic primitives used across Filecoin and assess their security assumptions in a post-quantum setting.
2. **Alternative constructions:** Evaluate standardised and emerging post-quantum signatures, key-establishment mechanisms, hash constructions and proof systems.
3. **Performance and economic benchmarking:** Measure signature and proof sizes, verification time, gas, chain bandwidth, storage overhead and storage-provider hardware costs.
4. **Implementation and dependency mapping:** Identify the changes and dependencies across Lotus, Forest, Venus, Curio, builtin-actors, ref-fvm, rust-fil-proofs, Kubo, Boxo, libp2p and multiformats where relevant.
5. **Working prototype:** Implement and evaluate a promising component in a development environment or devnet.
6. **Migration roadmap:** Recommend a staged path, distinguishing changes possible without a network upgrade from those requiring protocol coordination or an upgrade.

## Research scope

### 1. Cryptographic inventory and security assessment

Establish where cryptographic primitives are used in Filecoin's protocol, specifications and implementations.

| Primitive / construction | Areas of investigation |
|---|---|
| BLS signatures and pairings | Current protocol usage, quantum exposure, aggregation and alternative signature approaches |
| Groth16 | Proof-system assumptions, setup considerations and post-quantum alternatives |
| Poseidon | Algebraic hash assumptions, parameter choices and security margins |
| ECDSA | Quantum exposure and migration options |
| Blake family | Hash security and quantum search considerations |
| SHA family | Post-quantum security margins and parameter selection |
| Keccak | Quantum security margins and parameter selection |
| libp2p peer identity keys | Key formats, identity compatibility, signatures and opt-in post-quantum identity support |
| IPNS signing keys | Key-code representation, signing context and decoupling from libp2p-specific wrappers |

For each primitive, document its use, implementation locations, security assumptions, candidate alternatives, operational implications and migration dependencies.

### 2. Standardised post-quantum algorithms

The initial research should include the NIST standards relevant to key establishment and digital signatures:

| Algorithm | Role | Standard |
|---|---|---|
| ML-KEM | Key encapsulation mechanism | [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) |
| ML-DSA | Digital signatures | [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) |
| SLH-DSA | Stateless hash-based digital signatures | [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) |

These are candidate building blocks for evaluation, not automatic recommendations for every Filecoin use case. Their suitability must be assessed against the protocol's security, interoperability and economic requirements.

Research should also consider hash-based signatures, lattice-based constructions, post-quantum zero-knowledge proof systems, STARKs, alternative SNARK constructions and hybrid classical/post-quantum approaches.

### 3. Existing ecosystem work and standards activity

This initiative will track and build on relevant work already underway across Kubo, libp2p, IPNS and multiformats.

#### Kubo post-quantum key support

A key ecosystem reference is [Kubo issue #11281: Post-quantum key support in Kubo](https://github.com/ipfs/kubo/issues/11281), opened to coordinate analysis and community input on post-quantum support.

The discussion identifies the need for opt-in post-quantum support well ahead of any forced migration and highlights the importance of multi-year upgrade lead time for large public and private swarms.

Topics raised include:

- Support for post-quantum keys in Kubo's `ipfs key` commands.
- The relationship between libp2p peer identities and IPNS keys.
- Key-format and codec support across libp2p and multiformats.
- IPNS signing and key representation.
- HTTP-only Kubo operation using identities, routing and retrieval mechanisms that do not depend on a libp2p-key-based TLS tunnel or stack.
- Interoperability, migration planning and community coordination.

The issue also discusses store-now, decrypt-later risk and the importance of evaluating connection-layer forward secrecy.

#### Multiformats and key codecs

Multicodec code points for the NIST post-quantum algorithms are registered or under discussion in the multiformats project. Relevant work includes:

- [ML-KEM public keys – multicodec #358](https://github.com/multiformats/multicodec/issues/358)
- [ML-DSA public key multicodecs – multicodec #392](https://github.com/multiformats/multicodec/issues/392)
- [SLH-DSA public keys – multicodec #394](https://github.com/multiformats/multicodec/issues/394)
- [ML-DSA private keys – multicodec #399](https://github.com/multiformats/multicodec/issues/399)
- [Self-describing key container codecs (PKIX, PKCS#8, COSE_Key) – multicodec #400](https://github.com/multiformats/multicodec/issues/400)
- [JWK and JWK Set key codecs – multicodec #403](https://github.com/multiformats/multicodec/issues/403)

These efforts are relevant to portable key representation, serialization and interoperability across implementations.

#### libp2p identity and key support

Relevant specifications and implementation work include:

- [RFC-0004: ML-DSA Key Support for libp2p Peer Identities – libp2p/specs #710](https://github.com/libp2p/specs/issues/710)
- [Support for PKIX and PKCS#8 keys – libp2p/specs #711](https://github.com/libp2p/specs/issues/711)
- [PKIX documentation – libp2p/specs #717](https://github.com/libp2p/specs/issues/717)

Research and implementation tracking should cover the new key type in go-libp2p, cross-implementation interoperability tests (including Go and JavaScript), and a go-libp2p release that supports the new key type.

The goal is not to change the default key type away from Ed25519. Default-key policy is a separate decision. This initiative focuses on viable, opt-in post-quantum support and migration readiness.

#### IPNS and Boxo

IPNS introduces additional key-format and signing considerations. Research questions include:

- Whether IPNS should use key codes directly rather than a libp2p-key protobuf wrapper.
- Whether PKIX and PKCS#8 containers provide a more interoperable representation.
- Whether IPNS signing should use an IPNS-specific signing context.
- What changes are needed in Boxo's gateway, IPNS and namesystem components.
- How Kubo's `ipfs name` commands can support the resulting key and signing model.

Relevant specifications and implementation discussions should be tracked as they evolve.

#### HTTP-oriented IPFS operation

Another area for investigation is an HTTP-only Kubo mode in which identities, routing and retrieval can operate using standardised envelopes and HTTP signatures (including [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421)), rather than relying on a libp2p-key-based TLS tunnel or stack.

This is a broader decoupling and architecture question, not simply a post-quantum algorithm substitution. The research should evaluate its scope, dependencies, security properties and relationship to IPNS migration.

#### Related identity migration research

The initiative will also review approaches that allow existing classical identities to transition safely.

One example is [keygraft](https://github.com/beardthelion/keygraft), which explores binding an ML-DSA-65 key to an existing Ed25519 `did:key` / multicodec identity using a SHA-256 pre-rotation commitment. Its accompanying `pqpolicy` crate explores mixed classical and post-quantum threshold policies. The project reports versioned test vectors with Rust and TypeScript implementations.

This is a relevant research contribution to evaluate, not a preselected Filecoin design.

### 4. Performance and economic analysis

Security alone does not determine whether a cryptographic alternative is viable for Filecoin. Post-quantum constructions can have larger keys, signatures and proofs, and may require more computation or memory.

| Metric | What we will measure |
|---|---|
| Public and private key size | Serialization size and storage implications |
| Signature size | Bytes per signature and aggregation characteristics |
| Proof size | On-chain and off-chain proof data |
| Verification time | CPU time and computational complexity |
| Gas consumption | On-chain verification and execution costs |
| Chain bandwidth | Additional network traffic and blockspace requirements |
| Storage overhead | Additional state and persistent storage requirements |
| Hardware requirements | CPU, memory and storage-provider resource consumption |
| Operational economics | Effects on providers, clients and network participants |

Benchmarks should use documented hardware, software versions, parameters and workloads so that results are reproducible and comparable.

### 5. Filecoin implementation and dependency mapping

Map cryptographic dependencies across the Filecoin ecosystem and identify the likely impact of potential changes.

| Repository / component | Research focus |
|---|---|
| [Lotus](https://github.com/filecoin-project/lotus) | Node implementation, protocol integration and cryptographic dependencies |
| [Forest](https://github.com/ChainSafe/forest) | Rust implementation and cryptographic compatibility |
| Venus | Implementation-specific cryptographic usage |
| Curio | Storage-provider workflows and proof dependencies |
| builtin-actors | Actor-level cryptographic operations and protocol assumptions |
| ref-fvm | VM execution and cryptographic precompiles |
| [rust-fil-proofs](https://github.com/filecoin-project/rust-fil-proofs) | Storage proof systems and underlying cryptographic constructions |
| [Kubo](https://github.com/ipfs/kubo) | Key commands, identities, IPNS and HTTP-oriented operation |
| [Boxo](https://github.com/ipfs/boxo) | Gateway, IPNS and namesystem integration |
| [go-libp2p](https://github.com/libp2p/go-libp2p) and other libp2p implementations | Peer identity keys, transport security and interoperability |
| [multiformats](https://github.com/multiformats) | Key codecs, multicodec assignments and portable representations |

The dependency map should distinguish protocol-level changes, implementation-level changes, shared library changes and application-level migration work.

### 6. Working prototype

Develop a working prototype demonstrating the feasibility of a promising post-quantum alternative or migration component.

Candidate prototype areas may include:

- ML-DSA key support in an identity or signing workflow.
- A key-codec and key-container interoperability path.
- A hybrid classical/post-quantum identity binding or migration mechanism.
- A post-quantum verification component relevant to Filecoin proofs.
- A selected proof-system component with measurable Filecoin-relevant costs.

The prototype will be selected based on the initial research and feasibility assessment. It should run in a development environment or devnet where practical.

Expected outputs:

- Reproducible implementation and setup instructions.
- Documented architecture and integration points.
- Test cases and validation results.
- Cross-implementation interoperability results where applicable.
- Key, signature or proof-size comparisons.
- Verification and computational cost measurements.
- Economic implications, limitations and open questions.

The prototype is for research and evaluation, not production deployment.

## Expected deliverables

| Deliverable | Description |
|---|---|
| D1: Cryptographic inventory | Mapping of primitives, use cases and implementation locations |
| D2: Security assessment | Quantum security analysis and candidate alternatives |
| D3: Comparative benchmarks | Performance, resource and economic measurements |
| D4: Dependency map | Cross-repository analysis covering Filecoin and relevant IPFS/libp2p components |
| D5: Working prototype | Demonstration of a selected alternative or migration component |
| D6: Migration roadmap | Staged migration plan, including changes possible without network upgrades |
| D7: Final report | Consolidated findings, recommendations, benchmarks and references |

## Proposed work plan

### Phase 1 – Research and inventory

- Review existing Filecoin and ecosystem research.
- Catalogue cryptographic primitives and their use.
- Map relevant specifications, repositories and active discussions.
- Prioritise security and migration questions.

### Phase 2 – Alternatives and feasibility

- Evaluate standardised post-quantum algorithms and proof systems.
- Compare key formats, codecs and identity representations.
- Assess compatibility and implementation maturity.
- Identify the most promising prototype candidate.

### Phase 3 – Prototype and benchmarks

- Implement the selected proof of concept.
- Develop repeatable test and benchmark workloads.
- Measure security-relevant properties, sizes, performance and costs.
- Document interoperability and integration findings.

### Phase 4 – Migration planning

- Identify changes that can be made without a network upgrade.
- Identify protocol and implementation changes requiring coordination.
- Evaluate hybrid and opt-in transition strategies.
- Document compatibility, operational and ecosystem risks.

### Phase 5 – Report and roadmap

- Consolidate research and benchmark results.
- Prioritise recommendations by urgency, feasibility and impact.
- Compare Filecoin's position with other ecosystems.
- Publish a staged roadmap and areas for follow-on work.

## Out of scope

- Production deployment or activation of post-quantum cryptography.
- Designing new cryptographic primitives.
- Unilateral changes to Filecoin protocol specifications.
- Changing default key types as part of this research.
- Recommending a network upgrade without appropriate ecosystem review and coordination.

Any production adoption would require independent cryptographic review, implementation, testing and the relevant Filecoin governance and upgrade processes.

## Collaboration and contributions

We welcome contributions from cryptographers, protocol engineers, Filecoin and IPFS developers, researchers, storage providers and the wider decentralised infrastructure community.

Relevant expertise includes:

- Post-quantum cryptography and applied cryptographic engineering.
- Zero-knowledge proofs, SNARKs and STARKs.
- Filecoin storage proofs and protocol engineering.
- libp2p, IPFS, IPNS and multiformats.
- Rust, Go, JavaScript and systems programming.
- Performance benchmarking and hardware optimisation.
- Protocol economics and migration planning.

Ways to contribute:

1. Review cryptographic primitives and their security assumptions.
2. Research post-quantum alternatives and academic publications.
3. Map dependencies in Filecoin, Kubo, Boxo, libp2p and multiformats.
4. Review relevant specifications and open implementation discussions.
5. Build proof-of-concept integrations and interoperability tests.
6. Develop reproducible benchmarks.
7. Analyse performance and economic trade-offs.
8. Document migration strategies and open questions.

Research notes, issue triage, documentation, code and technical reviews are all valuable contributions.

## Working principles

- **Security first:** Ground recommendations in established cryptographic research and explicit security assumptions.
- **Evidence over speculation:** Support conclusions with reproducible benchmarks and documented analysis.
- **Economic sustainability:** Account for Filecoin's chain, storage-provider and operational constraints.
- **Incremental migration:** Prefer staged and interoperable transitions over disruptive changes.
- **Opt-in readiness:** Enable evaluation and adoption paths before any forced migration is necessary.
- **Open research:** Publish findings, methods, benchmarks and limitations transparently.
- **Ecosystem collaboration:** Build on ongoing work across Filecoin, IPFS, libp2p and multiformats.

## Initial resources

- [Filecoin R&D – RFP 6: Quantum Readiness for Filecoin](https://www.filpgf.io/rnd/#rfp-6)
- [Post-Quantum Cryptography (PQC) Research and Ecosystem Roadmap & Milestones](https://github.com/seetadev/PQ-FIL/blob/main/post_quantum_filecoin_ipfs_research_ecosystem_roadmap.md)
- [Kubo issue #11281 – Post-quantum key support in Kubo](https://github.com/ipfs/kubo/issues/11281)
- [NIST Post-Quantum Cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [NIST FIPS 203 – ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [NIST FIPS 204 – ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [NIST FIPS 205 – SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)
- [libp2p specifications](https://github.com/libp2p/specs)
- [Multiformats and multicodec](https://github.com/multiformats/multicodec)
- [Keygraft reference implementation](https://github.com/beardthelion/keygraft)
- [Filecoin documentation](https://docs.filecoin.io/)

## Project status

**Research initiative – initial exploration and collaboration.**

This repository is the shared workspace for research documentation, technical discussions, dependency mapping, prototype development and benchmarking results. Findings and implementation artifacts will be published progressively as the work advances.


## Research and Ecosystem References

Through our ongoing volunteer efforts, we have been learning, researching, and contributing to post-quantum (PQ) cryptography, networking, and identity infrastructure across the libp2p and Ethereum ecosystems, while actively participating in technical discussions, implementation work, ecosystem initiatives, and community workshops.

### 1. Post-Quantum Infrastructure Roadmap

Collaborative research and ecosystem initiatives focused on advancing post-quantum infrastructure across the Ethereum, Filecoing and Web3 ecosystem.

- **Collaborative efforts in PQ @ Ethereum Ecosystem**
  - [Technical Research: Collaborative Post-Quantum Infrastructure](https://hackmd.io/@adust/Sy39dpKy7l)
- **Ethereum Research: Identifying Nodes with Post-Quantum Keys**
  - [Research Discussion](https://ethresear.ch/t/identifying-nodes-with-post-quantum-keys/26386)
  - [Post-Quantum Cryptography (PQC) Research in Filecoin and IPFS and Ecosystem Roadmap & Milestones](https://github.com/seetadev/PQ-FIL/blob/main/post_quantum_filecoin_ipfs_research_ecosystem_roadmap.md)
- **Post-Quantum Networking and Identity Infrastructure Roadmap**
  - [libp2p 2035 – Research and Ecosystem Roadmap](https://github.com/seetadev/libp2p-2035/discussions/20)
- **PQ-Eth Roadmap and Devcon Session**
  - [PQ-Eth](https://libp2p.tech/pq-eth)

### 2. libp2p Specifications and Implementations

Relevant protocol specifications, standardization efforts, and implementation work supporting post-quantum cryptography and interoperable peer identity infrastructure.

- **PKIX Support**
  - [libp2p Specifications PR #717](https://github.com/libp2p/specs/pull/717)
- **PKIX and PKCS#8 Key Support**
  - [libp2p Specifications PR #711](https://github.com/libp2p/specs/pull/711)
- **COSE Key Support**
  - [libp2p Specifications PR #712](https://github.com/libp2p/specs/pull/712)
- **ML-DSA Peer Identity Support (RFC-0004)**
  - [libp2p Specifications PR #710](https://github.com/libp2p/specs/pull/710)
- **Hybrid Post-Quantum QUIC Key Exchange in py-libp2p**
  - [py-libp2p PR #1619](https://github.com/libp2p/py-libp2p/pull/1619)

### 3. Research, Workshops, and Ecosystem Participation

Research presentations, technical workshops, and ecosystem collaborations advancing resilient networking, post-quantum security, and decentralized infrastructure.

- **Devcon 8 – Resilient Networking Hub: Building Resilient Ethereum**
  - [Resilient Networking Hub](https://app.devcon.org/schedule/resilient-networking-hub-building-resilient-ethereum)
- **Devcon 8 – Resilient Networking Session**
  - [Session Details](https://app.devcon.org/schedule/resilient-networking-s36)
- **PQ-Eth Roadmap and Devcon Session**
  - [PQ-Eth](https://libp2p.tech/pq-eth)
- **Shouki Tsuda – Devcon Speaker Profile and Sessions**
  - [Devcon 8 Speaker Profile](https://cfp.devcon.org/devcon8/speaker/NEWJKN/)
- **University of Tokyo / BGIN – BSAQ2026 Workshop**
  - [Workshop Programme](https://bgin-global.org/events/20261130-bsaq2026#program)
- **Related Research Discussion**
  - [1 - Research and Ecosystem Discussion on X](https://x.com/adust09/status/2125509226198085712)
  - [2 - Research and Ecosystem Discussion on X](https://x.com/adust09/status/2132499468779933832)


*These references provide a foundation for understanding ongoing research, protocol standardization, implementation efforts, and ecosystem collaboration toward quantum-resistant networking and identity infrastructure.*

**Let's prepare Filecoin for the post-quantum era through rigorous research, practical engineering and open collaboration.**
