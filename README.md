# PQ-FIL

# Quantum Readiness for Filecoin

**Researching, benchmarking and prototyping Filecoin's transition towards post-quantum cryptography.**

[![Status](https://img.shields.io/badge/Status-Research%20%26%20Development-blue)]()
[![Ecosystem](https://img.shields.io/badge/Ecosystem-Filecoin-0090FF)]()
[![Focus](https://img.shields.io/badge/Focus-Post--Quantum%20Cryptography-purple)]()
[![Contributions](https://img.shields.io/badge/Contributions-Welcome-brightgreen)]()

## Overview

Quantum computing represents a long-term challenge for the cryptographic foundations of blockchain networks and decentralised infrastructure.

Filecoin relies on a combination of established cryptographic primitives, including BLS signatures and pairings, Groth16 proofs, Poseidon, ECDSA, and the Blake, SHA and Keccak hash families. While these primitives have served the network well, advances in quantum computing, post-quantum cryptography and next-generation proof systems make it increasingly important to understand their long-term security implications.

**Quantum Readiness for Filecoin** is a volunteer-driven research and engineering initiative focused on evaluating the quantum resilience of Filecoin's cryptographic infrastructure and identifying practical migration pathways.

Our objective is to move beyond theoretical assessments and develop an evidence-based understanding of the security, performance and economic implications of potential post-quantum alternatives.

The initiative aims to produce a comprehensive technical report, a working prototype and a prioritised roadmap that can help the Filecoin ecosystem make informed long-term cryptographic decisions.

## Objectives

We aim to address five primary objectives:

1. **Cryptographic Security Assessment:** Evaluate the quantum security outlook of cryptographic primitives currently used across the Filecoin protocol and its supporting infrastructure.
2. **Alternative Cryptographic Constructions:** Identify and assess suitable post-quantum signatures, proof systems and hash constructions, including relevant SNARK and STARK developments.
3. **Performance and Economic Benchmarking:** Quantify the impact of potential alternatives on verification time, proof and signature sizes, gas consumption, chain bandwidth, storage requirements and hardware costs.
4. **Working Prototype:** Implement and benchmark a promising cryptographic alternative or proof-system component in a Filecoin development environment.
5. **Migration Roadmap:** Develop a staged, technically grounded migration strategy that considers protocol compatibility, implementation dependencies and network upgrade requirements.

## Research Scope

### 1. Cryptographic Inventory and Security Assessment

Establish a systematic inventory of cryptographic primitives used across Filecoin.

| Primitive / Construction | Areas of Investigation |
|---|---|
| BLS signatures | Quantum vulnerability, signature aggregation and post-quantum alternatives |
| Pairings | Long-term security of pairing-based cryptography |
| Groth16 | Quantum implications for trusted setups and proof-system security |
| Poseidon | Quantum resistance of algebraic hash constructions and parameter considerations |
| ECDSA | Exposure to quantum attacks and migration alternatives |
| Blake family | Hash security and quantum search considerations |
| SHA family | Post-quantum security margins and alternative configurations |
| Keccak | Quantum security margins and parameter selection |

For each primitive, the research will investigate:

- Where and how it is used in Filecoin.
- Relevant protocol specifications and implementation locations.
- Its classical and quantum security assumptions.
- Potential vulnerabilities under sufficiently capable quantum adversaries.
- Candidate post-quantum alternatives.
- Implementation complexity and migration considerations.

### 2. Post-Quantum Alternatives

Evaluate potential alternatives across relevant cryptographic categories.

Areas of investigation include:

- Post-quantum digital signature schemes.
- Hash-based signature constructions.
- Lattice-based cryptographic schemes.
- Post-quantum zero-knowledge proof systems.
- STARK-based and alternative SNARK constructions.
- Quantum-resistant hash configurations.
- Hybrid classical and post-quantum cryptographic approaches.

The evaluation will consider established standardisation efforts, including NIST post-quantum cryptography standards, alongside emerging research and constructions relevant to blockchain systems.

The goal is not to design new cryptographic primitives, but to evaluate existing constructions and determine their suitability for Filecoin.

### 3. Performance and Economic Analysis

Security alone is not sufficient to determine whether a cryptographic alternative is viable for Filecoin.

Post-quantum constructions can introduce significantly larger signatures, proofs and public keys, as well as higher computational and verification costs.

We will evaluate alternatives against the following dimensions:

| Metric | What We Will Measure |
|---|---|
| Signature size | Bytes per signature and impact of aggregation |
| Proof size | Size of cryptographic proofs and on-chain data |
| Verification time | CPU time and computational complexity |
| Gas consumption | On-chain verification and execution costs |
| Chain bandwidth | Additional network traffic and blockspace requirements |
| Storage overhead | Additional state and persistent storage requirements |
| Hardware requirements | CPU, memory and storage-provider resource consumption |
| Operational economics | Impact on storage providers, clients and network participants |

Where possible, benchmarks will use comparable hardware, datasets and workloads to ensure meaningful comparisons.

An important consideration throughout this work is ensuring that quantum readiness does not introduce economically prohibitive costs for storage providers or undermine Filecoin's scalability.

### 4. Filecoin Implementation and Dependency Mapping

Map the cryptographic dependencies across the Filecoin ecosystem, identifying where changes may be required and how they propagate through different implementations.

Initial areas of investigation:

| Repository / Component | Research Focus |
|---|---|
| Lotus | Cryptographic dependencies, node implementation and protocol integration |
| Forest | Rust implementation compatibility and cryptographic dependencies |
| Venus | Implementation-specific cryptographic usage |
| Curio | Storage-provider workflows and proof-related dependencies |
| builtin-actors | Actor-level cryptographic operations and protocol assumptions |
| ref-fvm | Virtual machine execution and cryptographic precompiles |
| rust-fil-proofs | Storage proof systems and underlying cryptographic constructions |

The dependency mapping will help identify:

- Shared cryptographic libraries and dependencies.
- Protocol-level versus implementation-level changes.
- Compatibility requirements across Filecoin clients.
- Potential migration paths without network upgrades.
- Changes that would require coordinated protocol or network upgrades.

### 5. Working Prototype

Develop a working prototype demonstrating the feasibility of a promising post-quantum cryptographic alternative.

The prototype will focus on a carefully selected component, such as:

- An alternative signature scheme.
- A post-quantum verification component.
- An alternative proof-system construction.
- A hybrid cryptographic approach.

The prototype should run in a Filecoin development environment or devnet, wherever practical.

Expected prototype outputs:

- Reproducible implementation.
- Documented architecture and integration points.
- Test cases and validation results.
- Performance benchmarks.
- Signature or proof-size comparisons.
- Verification and computational cost measurements.
- Economic implications and identified limitations.

The prototype is intended for research and evaluation, not production deployment.

## Expected Deliverables

| Deliverable | Description |
|---|---|
| D1: Cryptographic Inventory | Comprehensive mapping of cryptographic primitives and their usage across Filecoin |
| D2: Security Assessment | Quantum security analysis and candidate alternatives for each relevant primitive |
| D3: Comparative Benchmarking | Quantitative comparison of security, performance, resource requirements and economic implications |
| D4: Dependency Map | Cross-repository dependency analysis covering major Filecoin implementations |
| D5: Working Prototype | Demonstration of a promising alternative cryptographic construction in a development environment |
| D6: Migration Roadmap | Prioritised, staged migration strategy, including changes possible without network upgrades |
| D7: Final Research Report | Consolidated technical report with findings, recommendations, benchmarks and references |

## Migration Strategy

A central outcome of this initiative will be a practical migration roadmap.

Rather than assuming that all cryptographic components need to change simultaneously, we will investigate a staged approach.

Potential phases:

**Phase 1 – Assessment and Prioritisation**

- Inventory cryptographic dependencies.
- Assess quantum security exposure.
- Identify the most critical protocol components.
- Evaluate candidate alternatives.

**Phase 2 – Compatibility and Low-Disruption Changes**

- Identify cryptographic configurations that can evolve without a network upgrade.
- Examine application-level and implementation-level alternatives.
- Investigate hybrid approaches and backward compatibility.

**Phase 3 – Prototyping and Benchmarking**

- Select a promising cryptographic component.
- Develop a working prototype.
- Measure performance, resource consumption and economic impact.
- Validate findings in a development environment.

**Phase 4 – Protocol-Level
