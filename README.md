# JB · iconbaypark2900

### Research systems for quantum computing, biomedical evidence, and AI architecture

[Homepage](https://iconbaypark2900.github.io) · [Hugging Face](https://huggingface.co/iconbaypark2900) · [ORCID 0009-0008-2402-9592](https://orcid.org/0009-0008-2402-9592) · [Zenodo preprint](https://doi.org/10.5281/zenodo.25667157) · [iconbaypark@proton.me](mailto:iconbaypark@proton.me)

I build systems that make their own evidence inspectable. A result should lead to a dataset, configuration, benchmark, decision record, structure file, circuit, validation report, or preserved failure.

The three projects below are the closest to production. Every project named on this page is public.

## Paper

**[What Happens When Context Compaction Drops Tool Results? A Small Case Study with One Local Model](https://doi.org/10.5281/zenodo.25667157)**
Preprint, December 2026, with code and raw results. Six questions and one model, so it shows how one local agent behaved, not how often such errors happen.

Datasets on Hugging Face:

- [The paper's questions and answers](https://huggingface.co/datasets/iconbaypark2900/compaction-dropped-tool-results)
- [Step-tracking puzzles](https://huggingface.co/datasets/iconbaypark2900/step-tracking-puzzles): 55 puzzles that test whether a model can follow many small steps, with scored answers from five local models

## Selected work

Each system is drawn as a chart. Follow the arrows: blue slanted boxes are data going in or out, drums are data stores, plain boxes are steps, the diamond is a decision, green six-sided boxes are checks you can rerun, and red marks a stop or a known weakness.

### Quantum · Quantum Practitioner Lab

**Quantum methods measured against classical baselines, with the losses reported**

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 200}}}%%
flowchart TD
    P[/"One problem<br/>such as a real H2 Hamiltonian, Max-Cut or real Hetionet data"/]
    P -- "solved the classical way" --> C["Classical baseline"]
    P -- "solved with a circuit" --> Q["Quantum circuit<br/>Qiskit 2.x, V2 primitives"]
    Q --> N["Device noise model<br/>depolarizing and readout noise"]
    N --> X{{"PennyLane cross-check<br/>key results verified independently"}}
    C --> R[/"Reported comparison<br/>also when the classical method wins"/]
    X --> R
    W{{"Weekly check<br/>the tests run against Qiskit pre-releases"}} -.-> Q
    classDef data fill:#dbeafe,stroke:#1d4ed8,color:#0b1f44
    classDef check fill:#dcfce7,stroke:#15803d,color:#052e16
    classDef choice fill:#fef3c7,stroke:#b45309,color:#451a03
    classDef stop fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class P,R data
    class X,W check
```

> **Honest limit:** Every circuit is small and every result is simulated. IBM Runtime and CUDA-Q backends were dropped.  
> **Verdict:** Nothing is labelled quantum unless it actually runs a circuit.

[Repository](https://github.com/iconbaypark2900/quantum-practitioner-lab) · [Status](https://github.com/iconbaypark2900/quantum-practitioner-lab#status) · [What this does not show](https://github.com/iconbaypark2900/quantum-practitioner-lab#what-this-does-not-show)

<details>
<summary>The evidence, line by line</summary>

| Inspect | Evidence |
| --- | --- |
| Implemented | VQE on a real H2 Hamiltonian, ADAPT-VQE, QAOA for portfolio selection and Max-Cut, quantum kernel and VQC classification on real Hetionet data, Trotterization, and PDEs (HHL, heat equation, Black-Scholes) |
| Baselines | Every quantum method is compared against a classical baseline, and the result is reported when the classical method wins |
| Independent verification | Key results cross-checked in PennyLane |
| Noise | Depolarizing and readout noise models, with every tutorial benchmarked under them |
| Forward compatibility | A weekly check runs the tests against Qiskit pre-releases |
| Honest limit | Every circuit is small and every result is simulated. IBM Runtime and CUDA-Q backends were dropped |
| Verdict | Nothing is labelled quantum unless it actually runs a circuit |

</details>

---

### Biomedical · Medical Evidence Graph & Outcomes Lab

**Clinical evidence retrieval with citations that survive the pipeline**

Evidence retrieval, from the sources to a cited answer:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 200}}}%%
flowchart TD
    A[/"PubMed"/] --> E
    B[/"ClinicalTrials.gov"/] --> E
    E["Curated entity extraction<br/>NLM / registry metadata, not keyword matching"]
    E --> G[("Neo4j<br/>evidence graph")]
    E --> O[("OpenSearch")]
    E --> V[("Qdrant")]
    G -- "graph traversal" --> F
    O -- "keyword search (BM25)" --> F
    V -- "vector search" --> F
    F["Graph-RAG fusion<br/>three result lists fused, citations carried through"]
    F --> ANS[/"Cited answers"/]
    classDef data fill:#dbeafe,stroke:#1d4ed8,color:#0b1f44
    classDef check fill:#dcfce7,stroke:#15803d,color:#052e16
    classDef choice fill:#fef3c7,stroke:#b45309,color:#451a03
    classDef stop fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class A,B,ANS data
```

Outcomes analytics, on cohort data that comes with the request:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 200}}}%%
flowchart TD
    K[/"Cohort data<br/>supplied with the request"/] --> S
    S["Survival and causal analytics<br/>Kaplan-Meier, Cox, propensity matching, ATE"]
    S --> OUT[/"Survival curves, hazard ratios, treatment effect estimates"/]
    T{{"Tested against known truth<br/>known hazard ratios, a known treatment effect"}} -.-> S
    classDef data fill:#dbeafe,stroke:#1d4ed8,color:#0b1f44
    classDef check fill:#dcfce7,stroke:#15803d,color:#052e16
    classDef choice fill:#fef3c7,stroke:#b45309,color:#451a03
    classDef stop fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class K,OUT data
    class T check
```

> **Honest limit:** OIDC/OPA not integrated. Vault, Presidio, MLflow and Langfuse not integrated. The README says so in a status table.  
> **Verdict:** A working evidence pipeline that names what is *not* wired up as plainly as what is.

[Repository](https://github.com/iconbaypark2900/medical_evidence_graph_outcomes_lab)

<details>
<summary>The evidence, line by line</summary>

| Inspect | Evidence |
| --- | --- |
| Survival analysis | Kaplan-Meier and Cox, tested against simulated cohorts with **known hazard ratios** |
| Causal inference | Propensity matching and ATE, tested against a **known treatment effect under confounding** |
| Graph methods | Adamic-Adar link suggestion and KG embeddings — both evaluated against baselines *before* being served |
| Retrieval | BM25 + vector + graph traversal, fused, with citations carried through |
| Entity extraction | Curated NLM / registry metadata, not keyword matching |
| Storage | Neo4j + OpenSearch + Qdrant, indexed together |
| Honest limit | OIDC/OPA not integrated; Vault, Presidio, MLflow and Langfuse not integrated — the README says so in a status table |
| Verdict | A working evidence pipeline that names what is *not* wired up as plainly as what is |

</details>

---

### AI architecture · Secure AI Data Governance Control Plane

**A policy decision point on the data path**

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 200}}}%%
flowchart TD
    R[/"Request<br/>principal · action · payload"/] --> C["Classification<br/>catalog + payload inspection"]
    C --> P{"Policy evaluation"}
    P -- "allow" --> O["Bound obligations<br/>duties that bind the caller"]
    P -- "require approval" --> H["A person decides first"]
    H -- "granted,<br/>policy is checked again" --> O
    P -- "deny" --> D["The request stops<br/>also if no policy matches or on an internal error"]
    O --> X["Redaction / tokenisation"]
    X --> E["Egress routing"]
    E --> L[("Tamper-evident audit log<br/>each exchange is sealed")]
    D --> L
    classDef data fill:#dbeafe,stroke:#1d4ed8,color:#0b1f44
    classDef check fill:#dcfce7,stroke:#15803d,color:#052e16
    classDef choice fill:#fef3c7,stroke:#b45309,color:#451a03
    classDef stop fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class R data
    class P choice
    class D stop
    class L check
```

> **Honest limit:** The taxonomy names its own boundaries: `pii.name` is a label, not a prohibition.  
> **Verdict:** A decision point, not a data store. It cannot govern traffic that never routes through it.

[Repository](https://github.com/iconbaypark2900/secure_ai_data_governance_control_plane)

<details>
<summary>The evidence, line by line</summary>

| Inspect | Evidence |
| --- | --- |
| Question answered | May **this principal** take **this action** on **this data**, right now — and what has to be stripped first? |
| Why store-level ACLs fail | A prompt is not a table: no schema, no owner. Access control at the store cannot see what a payload actually contains |
| Payload inspection | Detectors for PII and provider credentials — `sk-ant-`, AWS keys, generic `sk-` — with the overlap between patterns handled explicitly |
| Obligations | Duties that **bind** the caller rather than advise it; a prohibition cannot be outvoted by a permission added later |
| Human in the loop | Policy can require a person before an action proceeds |
| Proof | Each exchange sealed into a tamper-evident audit log |
| Enforcement points | A reference enforcement point, plus a second for tool calls |
| Honest limit | The taxonomy names its own boundaries — `pii.name` is a label, not a prohibition |
| Verdict | A decision point, not a data store. It cannot govern traffic that never routes through it |

</details>

---

## Other public systems

- [Satellite Tracker](https://github.com/iconbaypark2900/satellite-tracker): Do the predicted orbital positions match an external reference?
- [ChainStore IPFS](https://github.com/iconbaypark2900/chainStoreipfs): Can anyone check later which files an account recorded?
- [SourceLab AI](https://github.com/iconbaypark2900/sourcelab_ai_production_scaffold): Can a generated lesson prove its claims came from the source?

<details>
<summary>Details on these three systems</summary>

### Satellite Tracker

**Real-time orbital tracking, checked against JPL Horizons**

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 200}}}%%
flowchart TD
    T[/"Celestrak TLE feeds"/] --> S["SGP4 / SDP4 propagation"]
    S -- "positions" --> G[/"3D globe + ground tracks"/]
    S --> TT["Topocentric transform<br/>look angles for an observer"]
    TT --> PP[/"Pass prediction"/]
    TT --> V{{"Validation against JPL Horizons<br/>reproducible with pnpm validate"}}
    J[/"JPL Horizons<br/>the reference standard"/] --> V
    V --> N[/"0.015° median angle during passes<br/>0.15 km median slant range<br/>11 / 11 culminations matched"/]
    classDef data fill:#dbeafe,stroke:#1d4ed8,color:#0b1f44
    classDef check fill:#dcfce7,stroke:#15803d,color:#052e16
    classDef choice fill:#fef3c7,stroke:#b45309,color:#451a03
    classDef stop fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class T,J,G,PP,N data
    class V check
```

> **Where the numbers hold:** They were measured in the 48 hours after the element set was issued. Error growth is documented against TLE age.  
> **Verdict:** Accuracy is stated against an external standard and reproducible by command, not asserted.

[Repository](https://github.com/iconbaypark2900/satellite-tracker) · [Validation methodology](https://github.com/iconbaypark2900/satellite-tracker/blob/main/docs/VALIDATION.md)

<details>
<summary>The evidence, line by line</summary>

| Inspect | Evidence |
| --- | --- |
| Reference standard | JPL Horizons — methodology and limitations in `docs/VALIDATION.md`, reproducible with `pnpm validate` |
| Angular agreement | Median **0.015° during passes** and 0.002° over the whole sky, in the 48 hours after the element set was issued. Worst case 0.14° |
| Range agreement | **0.15 km median** slant range, 1.1 km worst, inside SGP4's own 1–3 km error envelope |
| Pass timing | **11 / 11 culminations** matched within the 1-minute sampling grid |
| Error growth | Documented against TLE age, and per-satellite epoch age is surfaced in the UI rather than hidden |
| Data sources | Celestrak as primary, AMSAT and r4uab as build-time cache mirrors, SATCAT for metadata |
| Stack | Next.js 15 App Router, Three.js + React Three Fiber, satellite.js (SGP4/SDP4), Zustand |
| Verdict | Accuracy is stated against an external standard and reproducible by command — not asserted |

</details>

---

### ChainStore IPFS

**A public record of files, kept by a contract**

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 200}}}%%
flowchart TD
    subgraph you["Your side: no server"]
        F[/"File"/] --> N["Your own IPFS node<br/>computes the content identifier (CID)"]
        N --> W["Your own wallet signs"]
    end
    W --> C["The contract records the CID for that account<br/>An entry cannot be changed or removed"]
    C --> L[/"Anyone can read the list"/]
    classDef data fill:#dbeafe,stroke:#1d4ed8,color:#0b1f44
    classDef check fill:#dcfce7,stroke:#15803d,color:#052e16
    classDef choice fill:#fef3c7,stroke:#b45309,color:#451a03
    classDef stop fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class F,L data
```

> **Honest limit:** Nothing stored is private, and a record does not keep the file available.  
> **Verdict:** A working demonstration. The contract is not audited and not deployed on a public network.

[Repository](https://github.com/iconbaypark2900/chainStoreipfs)

<details>
<summary>The evidence, line by line</summary>

| Inspect | Evidence |
| --- | --- |
| Contract | A small Solidity contract: add a CID, read an account's list. An entry cannot be changed or removed |
| Web page | Stores the file on your own IPFS node and asks your own wallet to sign. There is no server |
| Tests | Contract, page and upload command, two of them against a real IPFS node on every change |
| Honest limit | Nothing stored is private, and a record does not keep the file available |
| Verdict | A working demonstration. The contract is not audited and not deployed on a public network |

</details>

---

### SourceLab AI

**Generated lessons that show where their claims came from**

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 200}}}%%
flowchart TD
    A[/"Approved sources"/] --> B["Source pack"]
    B --> C["Lesson generation"]
    C --> D{{"Word-overlap check<br/>against the source"}}
    D --> E["Rubric-scored answers<br/>a rubric the learner can read"]
    E --> F["Adaptive next step"]
    F --> G{{"Release gate<br/>verify-release --strict must pass"}}
    G --> H[/"Release bundle<br/>checksums, SBOM and build attestation"/]
    D -.- W["A weak check<br/>22 of 24 false test claims still pass, and a test keeps that on record"]
    classDef data fill:#dbeafe,stroke:#1d4ed8,color:#0b1f44
    classDef check fill:#dcfce7,stroke:#15803d,color:#052e16
    classDef choice fill:#fef3c7,stroke:#b45309,color:#451a03
    classDef stop fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class A,H data
    class D,G check
    class W stop
```

> **The claim it refuses to make:** SourceLab does **not** claim correctness. A citation means the source is about the same thing, not that it proves the claim.  
> **Verdict:** Sources and scoring are visible. Proof that a source supports a claim is not solved yet.

[Repository](https://github.com/iconbaypark2900/sourcelab_ai_production_scaffold)

<details>
<summary>The evidence, line by line</summary>

| Inspect | Evidence |
| --- | --- |
| The claim it refuses to make | SourceLab does **not** claim correctness. A citation means the source is about the same thing, not that it proves the claim |
| Grounding | Each claim is matched to an approved source by the words they share. **22 of 24 false test claims still pass**, and a test keeps that on record |
| Scoring | Learner answers scored against a rubric the learner can read |
| Golden evals | 45 cases on the `pqc_v1` pack, runnable as a command |
| Release gate | `verify-release --strict` must pass before a release is a release |
| Supply chain | Release bundle, checksums, SBOM and build attestation |
| Interface | Next.js Run Studio over a local-first Python core |
| Verdict | Sources and scoring are visible. Proof that a source supports a claim is not solved yet |

</details>

---

</details>

## Engineering principles

1. **Artifacts over claims** — expose files, metrics, commands, and outputs.
2. **Baselines before novelty** — classical methods remain visible beside quantum or agentic methods.
3. **Provenance at every boundary** — identify data, model, backend, fallback, and run.
4. **Promotion is a decision** — a successful execution is not automatically a successful experiment.
5. **Failures remain part of the record** — weak results and blocked gates are useful evidence.

## Operating environment

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 200}}}%%
flowchart TD
    Q[/"Research question"/] --> E["GMKtec EVO-X2<br/>APIs, dashboards, orchestration, documentation, lightweight experiments"]
    Q --> D["NVIDIA DGX Spark<br/>embeddings, graph ML, quantum simulation, digital-twin workloads, local model serving"]
    E --> A[/"Inspectable artifacts<br/>results, reports, closeout"/]
    D --> A
    classDef data fill:#dbeafe,stroke:#1d4ed8,color:#0b1f44
    classDef check fill:#dcfce7,stroke:#15803d,color:#052e16
    classDef choice fill:#fef3c7,stroke:#b45309,color:#451a03
    classDef stop fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class Q,A data
```

## Core tools

**Languages:** Python, TypeScript, Java, SQL  
**ML / data:** PyTorch, scikit-learn, TensorFlow, NetworkX, PyKEEN  
**Quantum:** Qiskit, PennyLane, CUDA-Q  
**Systems:** FastAPI, Next.js, Docker, PostgreSQL, pgvector, Neo4j, Qdrant  
**Simulation:** NVIDIA Isaac Sim, Omniverse Replicator, Isaac Lab  
**Operations:** GitHub Actions, local model endpoints, DGX Spark, EVO-X2

---

I am interested in research engineering where reproducibility, honest evaluation, and system reliability matter as much as the model.
