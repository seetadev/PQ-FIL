### Post-Quantum Cryptography (PQC) Research and Ecosystem Roadmap & Milestones

**A collaborative research and implementation roadmap for Filecoin,
IPFS, Kubo, Boxo, libp2p, and multiformats**

**Status:** Proposed roadmap for research, ecosystem coordination, and
incremental implementation\
**Planning horizon:** 2027--2029 (indicative; subject to maintainer
agreement, specification maturity, resourcing, and security review)

------------------------------------------------------------------------

## 1. Purpose

This roadmap proposes a coordinated approach to post-quantum
cryptography (PQC) readiness across the Filecoin and IPFS ecosystems. It
is intended to be integrated with ongoing research, implementation,
standards, and ecosystem efforts---not to establish a parallel programme
or presume decisions on behalf of maintainers.

The work should turn existing discussions and specifications into
practical, interoperable capabilities. It should cover the cryptographic
building blocks, identity and key-management formats, secure
communications, IPNS, Kubo and Boxo integration, gateways, and the
assessment of Filecoin protocol-level dependencies.

The immediate objective is **opt-in PQ support and migration
readiness**, while preserving existing Ed25519-based identities and
established workflows. The roadmap does not propose changing the default
identity algorithm as a first step.

### Guiding principles

1.  **Backward compatibility:** Preserve existing identities and
    workflows while introducing PQ-capable alternatives.
2.  **Interoperability:** Use common specifications, registered
    multicodecs, reference vectors, and cross-implementation testing.
3.  **Crypto agility:** Make it possible to introduce, negotiate,
    combine, and migrate algorithms without redesigning entire systems.
4.  **Incremental adoption:** Allow operators and applications to adopt
    capabilities progressively, with sufficient notice and operational
    guidance.
5.  **Security-led engineering:** Include threat modelling, independent
    review, implementation hardening, and realistic performance testing.
6.  **Ecosystem coordination:** Reuse work already underway in libp2p,
    multiformats, IPFS, Kubo, Boxo, and Filecoin projects.

## 2. Scope and cryptographic foundations

The roadmap should evaluate the following NIST-standardized algorithms
in the contexts for which they are designed:

  -----------------------------------------------------------------------
  Standard          Algorithm         Primary role      Potential
                                                        ecosystem
                                                        applications
  ----------------- ----------------- ----------------- -----------------
  FIPS 203          ML-KEM            Key encapsulation Hybrid secure
                                      / key             transport and
                                      establishment     session-key
                                                        establishment

  FIPS 204          ML-DSA            Digital           Peer identities,
                                      signatures        signed records,
                                                        and service
                                                        authentication

  FIPS 205          SLH-DSA           Hash-based        An additional
                                      digital           signature option
                                      signatures        for use cases
                                                        requiring
                                                        hash-based
                                                        signatures
  -----------------------------------------------------------------------

Key establishment and digital signatures solve different problems. PQ
signatures do not, by themselves, provide quantum-resistant transport
confidentiality. The roadmap must therefore treat identity/signature
migration and transport/key-establishment migration as related but
distinct workstreams.

The work should also account for the store-now-decrypt-later (SNDL)
threat model: an adversary may capture encrypted traffic today with the
aim of decrypting it in the future. This makes assessment of
connection-layer key establishment and forward secrecy important
independently of the arrival date of cryptographically relevant quantum
computers.

## 3. Research and ecosystem workstreams

### Workstream A --- Cryptographic architecture, threat modelling, and dependency mapping

**Objective:** Establish a shared view of where cryptographic algorithms
are used and what needs to change.

Research and activities:

-   Map cryptographic dependencies across libp2p, multiformats, IPFS,
    Kubo, Boxo, gateways, and relevant Filecoin components.
-   Distinguish identity signatures, transport key establishment,
    content integrity, naming, authorization, consensus, and
    storage-proof dependencies.
-   Document threat models, security assumptions, trust boundaries, and
    long-term confidentiality requirements.
-   Identify algorithm negotiation, downgrade, fallback, and
    mixed-version interoperability risks.
-   Define migration principles for existing identities and long-lived
    signed records.
-   Identify where PQ adoption is feasible at the application or
    infrastructure layer and where protocol changes are required.

**Expected outputs:**

-   Cryptographic dependency inventory.
-   Threat model and security considerations.
-   Prioritized gap analysis.
-   Architecture decision records and implementation requirements.

### Workstream B --- Identity, key formats, and multiformats

**Objective:** Enable PQ-capable identities and interoperable key
representations.

Research and activities:

-   Progress ML-DSA support for libp2p peer identities.
-   Evaluate ML-KEM and SLH-DSA key representation requirements.
-   Advance multicodec registrations and associated key-format
    specifications.
-   Evaluate PKIX and PKCS#8 containers, as well as COSE Key and JWK/JWK
    Set representations.
-   Define import/export, serialization, validation, and signing-context
    requirements.
-   Specify how applications identify algorithms and key types without
    relying on implementation-specific wrappers.
-   Explore identity continuity, key rotation, pre-rotation commitments,
    recovery, and revocation.

**Expected outputs:**

-   Reviewed identity and key-format specifications.
-   Multicodec registrations and implementation guidance.
-   Versioned test vectors.
-   Key-management and migration recommendations.

### Workstream C --- libp2p secure transport and interoperability

**Objective:** Introduce PQ-capable key establishment while maintaining
interoperability with existing peers.

Research and activities:

-   Evaluate hybrid X25519 + ML-KEM handshakes, including ML-KEM-768
    where appropriate.
-   Assess integration with the relevant libp2p secure-transport
    protocol and session-key derivation.
-   Review forward-secrecy properties, authentication binding, downgrade
    resistance, and negotiation behaviour.
-   Implement and test support across Go, JavaScript, Rust, Python, and
    other relevant implementations as feasible.
-   Measure handshake latency, CPU, memory, bandwidth, key sizes, and
    signature sizes.
-   Test mixed classical/PQ networks and define safe compatibility
    behaviour.

**Expected outputs:**

-   Reviewed transport specification.
-   Reference implementations and reproducible interoperability tests.
-   Performance and security evaluation.
-   Implementation and deployment guidance.

### Workstream D --- IPNS, Boxo, and Kubo integration

**Objective:** Make PQ identities usable in IPFS naming and
node-management workflows.

Research and activities:

-   Extend Kubo key-management commands to support PQ key creation,
    import, export, and inspection.
-   Evaluate an IPIP to decouple IPNS key handling from the existing
    `libp2p-key` protobuf wrapper.
-   Evaluate standardized key containers such as PKIX and PKCS#8 for
    IPNS-related workflows.
-   Define IPNS-specific signing contexts and verification behaviour.
-   Implement the necessary support in Boxo IPNS, namesys, and gateway
    components.
-   Extend Kubo name commands to create and verify PQ-compatible IPNS
    records.
-   Preserve verification of existing records and define migration
    approaches for existing names.
-   Test resolver and gateway behaviour across mixed classical/PQ
    records.

**Expected outputs:**

-   IPIP or equivalent design proposal.
-   Boxo and Kubo implementation prototypes.
-   End-to-end IPNS test vectors.
-   Migration and operator documentation.

### Workstream E --- HTTP, gateways, delegated services, and retrieval

**Objective:** Assess PQ-capable authentication for services that
communicate over HTTP or use delegated infrastructure.

Research and activities:

-   Evaluate HTTP Message Signatures (RFC 9421) for service
    authentication and signed requests.
-   Assess how standardized identity envelopes and key formats can be
    used in HTTP-based workflows.
-   Explore HTTP-only Kubo configurations where appropriate, including
    identity, routing, and retrieval.
-   Review delegated routing and registration APIs and their
    identity-binding requirements.
-   Evaluate gateway authentication, service-to-service communication,
    and retrieval workflows.
-   Ensure this work complements rather than replaces libp2p
    peer-to-peer transport.

**Expected outputs:**

-   Architecture assessment for HTTP-based PQ authentication.
-   Prototype for selected gateway or delegated-service workflows.
-   Interoperability and operational guidance.

### Workstream F --- Filecoin protocol and storage infrastructure assessment

**Objective:** Determine which Filecoin protocol and infrastructure
components require PQ research, and identify the appropriate
implementation owners.

This workstream must remain distinct from PQ readiness in the
IPFS/libp2p networking stack. Adding PQ identities or transport to IPFS
does not automatically make Filecoin consensus, on-chain signatures, or
storage proofs quantum-resistant.

Research and activities:

-   Inventory signature and cryptographic dependencies in relevant
    Filecoin protocol components.
-   Assess wallet and actor signature schemes and message authorization.
-   Evaluate storage-provider and retrieval-provider identity and
    authentication requirements.
-   Review storage and retrieval deal authorization and service
    announcements.
-   Assess the cryptographic assumptions and dependencies of
    Proof-of-Replication (PoRep) and Proof-of-Spacetime (PoSt).
-   Examine consensus and message-signing dependencies where relevant.
-   Evaluate feasibility, verifier costs, proof sizes, performance, and
    protocol compatibility for potential PQ changes.
-   Coordinate findings with Filecoin implementers and relevant protocol
    maintainers.

**Expected outputs:**

-   Filecoin cryptographic dependency assessment.
-   Prioritized research questions and protocol-specific gap analysis.
-   Recommendations for further research, experiments, or formal
    protocol proposals.

### Workstream G --- Migration, observability, and ecosystem readiness

**Objective:** Make adoption measurable and operationally manageable.

Research and activities:

-   Define migration paths for node operators, application developers,
    storage providers, retrieval providers, and gateway operators.
-   Develop compatibility and readiness reporting.
-   Publish conformance suites and continuous interoperability tests.
-   Document key rotation, recovery, revocation, backup, and
    incident-response procedures.
-   Define how classical and PQ verification coexist during transition.
-   Track adoption, implementation status, security reviews, and known
    limitations.
-   Provide upgrade guidance with appropriate lead time before any
    ecosystem-wide transition is considered.

**Expected outputs:**

-   Migration playbooks.
-   Readiness dashboard or public status report.
-   Conformance and interoperability suites.
-   Operator and developer documentation.

## 4. Roadmap and milestones

The phases below are indicative planning windows, not committed release
dates. Workstreams can proceed in parallel where dependencies allow.
Milestone completion should be based on reviewable artefacts and test
results rather than calendar dates alone.

### Phase 1 --- Foundations and specification alignment

**Indicative window:** Q1--Q2 2027

**Focus:** Establish shared architecture, threat models, dependency
mapping, and specification priorities.

Activities:

-   Review Kubo issue #11281 and consolidate related work.
-   Map cryptographic dependencies across libp2p, multiformats, IPFS,
    Kubo, Boxo, and Filecoin.
-   Review the ML-DSA peer identity proposal and related key-format
    discussions.
-   Review ML-KEM, ML-DSA, and SLH-DSA multicodec work.
-   Evaluate PKIX, PKCS#8, COSE Key, and JWK/JWK Set approaches.
-   Identify the IPNS key-format decoupling questions.
-   Agree on test-vector, security-review, and interoperability
    requirements.
-   Establish coordination with relevant maintainers and the Filecoin
    Implementer Sync team.

**Milestone M1 --- Architecture and dependency baseline**

Completion evidence:

-   Published architecture and threat-model document.
-   Cryptographic dependency inventory.
-   Prioritized specification and implementation backlog.
-   Identified maintainers, contributors, and review dependencies.

**Milestone M2 --- Specification alignment**

Completion evidence:

-   Documented decisions or open questions for identity and key formats.
-   Agreed approach for transport research and hybrid key establishment.
-   Defined IPNS and Filecoin research tracks.
-   Initial test-vector and interoperability plan.

### Phase 2 --- Core prototypes and interoperability

**Indicative window:** Q2--Q3 2027

**Focus:** Validate PQ identity and transport designs in representative
implementations.

Activities:

-   Prototype ML-DSA identity support in go-libp2p.
-   Evaluate corresponding support in js-libp2p and other
    implementations.
-   Prototype or evaluate hybrid X25519 + ML-KEM transport.
-   Develop cross-implementation test vectors and conformance tests.
-   Test identity encoding, authentication, handshake negotiation, and
    session establishment.
-   Benchmark performance and resource overhead.
-   Review downgrade, fallback, and mixed-network behaviour.

**Milestone M3 --- PQ identity prototype**

Completion evidence:

-   Working prototype for creating and validating ML-DSA identities.
-   Reproducible test vectors.
-   Documented key-format and compatibility behaviour.

**Milestone M4 --- Transport interoperability prototype**

Completion evidence:

-   Demonstration of the selected hybrid key-establishment design.
-   Cross-implementation test results for participating implementations.
-   Performance measurements and security considerations.
-   Documented unresolved issues and next steps.

### Phase 3 --- IPFS naming and node integration

**Indicative window:** Q3--Q4 2027

**Focus:** Connect core PQ capabilities to IPNS, Boxo, and Kubo.

Activities:

-   Implement Kubo key-management workflow prototypes.
-   Develop the IPNS key-format decoupling proposal.
-   Evaluate IPNS-specific signing contexts.
-   Implement Boxo IPNS and namesys support.
-   Extend Kubo name workflows.
-   Test classical and PQ record verification.
-   Assess gateway and resolver compatibility.
-   Document identity migration and recovery scenarios.

**Milestone M5 --- PQ-capable IPNS and Kubo prototype**

Completion evidence:

-   Demonstration of PQ key creation and management in Kubo.
-   Boxo prototype for signing and verification.
-   End-to-end IPNS tests.
-   Documented compatibility and migration behaviour.

### Phase 4 --- Infrastructure and Filecoin pilots

**Indicative window:** Q4 2027--Q2 2028

**Focus:** Validate selected use cases in gateways, delegated services,
and Filecoin infrastructure.

Activities:

-   Pilot PQ-capable authentication for selected IPFS services.
-   Evaluate HTTP Message Signatures and identity-envelope approaches.
-   Test gateway, delegated-routing, registration, and retrieval
    workflows.
-   Work with Filecoin implementers to assess provider identities and
    protocol-level dependencies.
-   Research the applicability and constraints of PQ algorithms in
    relevant Filecoin protocol components.
-   Measure operational overhead and identify deployment constraints.

**Milestone M6 --- Ecosystem integration pilots**

Completion evidence:

-   At least one documented IPFS infrastructure pilot.
-   Results from a selected HTTP/gateway or delegated-service prototype.
-   Filecoin protocol cryptographic dependency assessment.
-   Performance, compatibility, and operational findings.

### Phase 5 --- Readiness, migration guidance, and progressive adoption

**Indicative window:** H2 2028--2029

**Focus:** Consolidate implementation guidance and prepare operators and
application developers for adoption.

Activities:

-   Publish migration guidance for node and service operators.
-   Expand conformance and interoperability testing.
-   Establish public implementation and readiness reporting.
-   Document key rotation, recovery, revocation, and incident-response
    procedures.
-   Evaluate algorithm agility and future standards developments.
-   Coordinate upgrade recommendations with ecosystem maintainers.
-   Identify remaining protocol-level research and standardization
    needs.

**Milestone M7 --- Ecosystem readiness package**

Completion evidence:

-   Published migration playbooks.
-   Reproducible conformance and interoperability suite.
-   Public status and readiness reporting.
-   Documented adoption recommendations and remaining gaps.

## 5. First 90 days: proposed starting plan

A focused initial programme can create useful outputs without waiting
for every specification or protocol decision to be finalized.

### Days 1--30 --- Consolidate and map

-   Review [Kubo #11281](https://github.com/ipfs/kubo/issues/11281).
-   Create a cross-project dependency map.
-   Review relevant libp2p and multicodec proposals.
-   Identify open architecture questions and implementation
    dependencies.
-   Coordinate with interested maintainers and Filecoin implementers.
-   Publish a short research plan and prioritized backlog.

**Output:** Shared technical baseline, open-questions register, and
agreed initial priorities.

### Days 31--60 --- Prototype and evaluate

-   Test ML-DSA identity creation and verification.
-   Evaluate hybrid X25519 + ML-KEM transport approaches.
-   Develop initial cross-language test vectors.
-   Explore IPNS key-format decoupling.
-   Benchmark key, signature, and handshake overhead.
-   Document compatibility and security considerations.

**Output:** Prototype results, test vectors, benchmark report, and
design recommendations.

### Days 61--90 --- Demonstrate and report

-   Demonstrate PQ identity creation and verification.
-   Demonstrate a selected transport or handshake prototype where
    implementation readiness permits.
-   Validate classical/PQ interoperability behaviour.
-   Present an IPNS/Kubo integration design.
-   Publish findings and proposed follow-on tasks.
-   Share a technical update with the Filecoin Implementer Sync team.

**Output:** Demonstration, research report, prioritized implementation
backlog, and next-phase proposal.

## 6. Success measures

Progress should be measured through verifiable engineering outputs.

  -----------------------------------------------------------------------
  Area                                Suggested measure
  ----------------------------------- -----------------------------------
  Architecture                        Dependency inventory, threat model,
                                      and reviewed design decisions

  Specifications                      Proposals reviewed, decisions
                                      recorded, and formats documented

  Identity                            Implementations that can create,
                                      encode, and verify PQ identities

  Transport                           Successful hybrid-handshake and
                                      interoperability tests

  Interoperability                    Passing cross-implementation test
                                      vectors and conformance suites

  IPNS/Kubo                           Working end-to-end PQ naming and
                                      key-management workflows

  Infrastructure                      PQ-capable pilots for selected
                                      gateways or delegated services

  Filecoin research                   Protocol dependency assessment and
                                      prioritized research questions

  Operations                          Published migration, recovery, and
                                      key-management guidance

  Ecosystem                           Maintainer participation,
                                      contributor engagement, and public
                                      progress reporting
  -----------------------------------------------------------------------

Metrics should be baselined before setting numerical adoption targets.
Implementation counts alone should not be treated as evidence of
security; independent review and reproducible testing remain essential.

## 7. Collaboration and contribution model

This roadmap is intended to complement existing ecosystem work and
provide a shared structure for research and contributions.

  -----------------------------------------------------------------------
  Ecosystem / project                 Potential contribution area
  ----------------------------------- -----------------------------------
  libp2p                              Peer identities, secure transport,
                                      protocol specifications,
                                      interoperability

  multiformats                        Key codecs, serialization,
                                      multicodec registrations

  IPFS / Kubo                         CLI workflows, identity management,
                                      node and gateway integration

  Boxo                                IPNS, namesys, gateway signing and
                                      verification

  Filecoin implementers               Protocol dependency mapping,
                                      storage-provider and proof-system
                                      research

  Community contributors              Reference implementations, test
                                      vectors, benchmarks, documentation,
                                      migration tooling
  -----------------------------------------------------------------------

### Potential volunteer contributions

Contributors can support:

1.  PQ architecture and cryptographic dependency mapping.
2.  Specification review and cross-project alignment.
3.  Go, JavaScript, Rust, and Python implementation research.
4.  Interoperability testing and reproducible test vectors.
5.  PQ performance benchmarking and operational evaluation.
6.  Documentation and migration guidance.
7.  Public progress reporting and ecosystem readiness tracking.

The preferred approach is to contribute to existing repositories,
specifications, and working groups wherever possible, with clear
ownership and review from the relevant maintainers.

## 8. Key references and pointers

The following links are starting points for coordinating the roadmap.
Their current status and scope should be checked with the relevant
maintainers before assigning milestones or delivery commitments.

### IPFS and Kubo

-   [Kubo #11281 --- Post-quantum key support in
    Kubo](https://github.com/ipfs/kubo/issues/11281)

### libp2p specifications

-   [libp2p #710 --- RFC-0004: ML-DSA Key Support for libp2p Peer
    Identities](https://github.com/libp2p/specs/issues/710)
-   [libp2p #711 --- Add support for PKIX and PKCS#8
    keys](https://github.com/libp2p/specs/issues/711)
-   [libp2p #717 --- PKIX
    documentation](https://github.com/libp2p/specs/issues/717)

### multiformats / multicodec

-   [multicodec #358 --- ML-KEM public-key
    multicodec](https://github.com/multiformats/multicodec/issues/358)
-   [multicodec #392 --- ML-DSA public-key
    multicodecs](https://github.com/multiformats/multicodec/issues/392)
-   [multicodec #394 --- SLH-DSA public-key
    multicodecs](https://github.com/multiformats/multicodec/issues/394)
-   [multicodec #399 --- ML-DSA private-key
    entries](https://github.com/multiformats/multicodec/issues/399)
-   [multicodec #400 --- Self-describing key-container
    codecs](https://github.com/multiformats/multicodec/issues/400)
-   [multicodec #403 --- JWK and JWK Set key
    codecs](https://github.com/multiformats/multicodec/issues/403)

### Identity continuity research

-   [Keygraft reference
    implementation](https://github.com/beardthelion/keygraft) ---
    research on binding existing Ed25519 identities to successor ML-DSA
    keys through pre-rotation commitments, alongside mixed classical/PQ
    policy work. This is a complementary research direction and should
    be evaluated independently.

### Standards and background

-   [NIST FIPS 203 --- Module-Lattice-Based Key-Encapsulation Mechanism
    Standard (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final)
-   [NIST FIPS 204 --- Module-Lattice-Based Digital Signature Standard
    (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final)
-   [NIST FIPS 205 --- Stateless Hash-Based Digital Signature Standard
    (SLH-DSA)](https://csrc.nist.gov/pubs/fips/205/final)
-   [RFC 9421 --- HTTP Message
    Signatures](https://www.rfc-editor.org/rfc/rfc9421)

------------------------------------------------------------------------

## 9. Important scope and sequencing considerations

1.  **Do not conflate networking readiness with protocol-level
    readiness.** PQ support in libp2p or IPFS does not automatically
    transition Filecoin consensus, wallet signatures, or storage proofs.
2.  **Do not assume one algorithm serves every purpose.** ML-KEM is for
    key establishment; ML-DSA and SLH-DSA are signature schemes.
3.  **Treat hybrid operation as an engineering and security design
    question.** Specify authentication binding, downgrade resistance,
    fallback behaviour, and key derivation rather than assuming that
    combining algorithms automatically provides the desired security
    properties.
4.  **Preserve existing identities during early adoption.** Opt-in
    support, identity continuity, and carefully planned migration should
    precede any discussion of changing defaults.
5.  **Keep dates indicative.** Milestones should be gated by
    specification review, implementation maturity, security assessment,
    and maintainer capacity.
6.  **Validate all protocol-specific proposals with their owners.** In
    particular, Filecoin proof systems and consensus dependencies
    require specialist protocol research.

## 10. Proposed outcome

The intended outcome is a coordinated, open, and measurable PQ-readiness
effort for Filecoin and IPFS. It should connect ongoing standards and
implementation work to practical deliverables: interoperable identities,
secure transport options, PQ-aware IPNS and Kubo workflows,
infrastructure pilots, Filecoin protocol research, and migration
guidance.

The programme should build on existing work, invite collaboration across
implementers and maintainers, and give operators and application
developers a realistic path to adopt PQ capabilities progressively and
safely.
