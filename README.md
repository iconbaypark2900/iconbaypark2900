# JB · iconbaypark2900

### Research systems for quantum computing, biomedical evidence, and AI architecture

[Homepage](https://iconbaypark2900.github.io) · [Hugging Face](https://huggingface.co/iconbaypark2900)

I build systems that make their own evidence inspectable. A result should lead to a dataset, configuration, benchmark, decision record, structure file, circuit, validation report, or preserved failure.

The three projects below are the closest to production. Every project named on this page is public.

## Selected work

### Quantum · Quantum Practitioner Lab

**Quantum methods measured against classical baselines, with the losses reported**

```text
problem
→ classical baseline
→ quantum circuit (Qiskit 2.x, V2 primitives)
→ device noise model
→ PennyLane cross-check
→ reported comparison
```

| Inspect | Evidence |
| --- | --- |
| Implemented | VQE on a real H2 Hamiltonian, ADAPT-VQE, QAOA for portfolio selection and Max-Cut, quantum kernel and VQC classification on real Hetionet data, Trotterization, and PDEs (HHL, heat equation, Black-Scholes) |
| Baselines | Every quantum method is compared against a classical baseline, and the result is reported when the classical method wins |
| Independent verification | Key results cross-checked in PennyLane |
| Noise | Depolarizing and readout noise models, with every tutorial benchmarked under them |
| Forward compatibility | A weekly check runs the tests against Qiskit pre-releases |
| Honest limit | Every circuit is small and every result is simulated. IBM Runtime and CUDA-Q backends were dropped |
| Verdict | Nothing is labelled quantum unless it actually runs a circuit |

[Repository](https://github.com/iconbaypark2900/quantum-practitioner-lab) · [Status](https://github.com/iconbaypark2900/quantum-practitioner-lab#status) · [What this does not show](https://github.com/iconbaypark2900/quantum-practitioner-lab#what-this-does-not-show)

---

### Biomedical · Medical Evidence Graph & Outcomes Lab

**Clinical evidence retrieval with citations that survive the pipeline**

```text
PubMed · ClinicalTrials.gov
→ curated entity extraction (NLM / registry metadata)
→ Neo4j evidence graph
→ OpenSearch + Qdrant indexing
→ graph-RAG fusion (BM25 + vector + traversal)
→ survival / causal analytics
→ cited answers
```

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

[Repository](https://github.com/iconbaypark2900/medical_evidence_graph_outcomes_lab)

---

### AI architecture · Secure AI Data Governance Control Plane

**A policy decision point on the data path**

```text
request (principal · action · payload)
→ classification (catalog + payload inspection)
→ policy evaluation
→ effect + bound obligations
→ redaction / tokenisation
→ egress routing
→ tamper-evident seal
```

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

[Repository](https://github.com/iconbaypark2900/secure_ai_data_governance_control_plane)

---

## Other public systems

| System | Question | Repository |
| --- | --- | --- |
| Satellite Tracker | Do the predicted orbital positions match an external reference? | [open repository](https://github.com/iconbaypark2900/satellite-tracker) |
| Financial Alpha & Risk Lab | Are these backtest results believable, or merely profitable? | [open repository](https://github.com/iconbaypark2900/financial_alpha_risk_research_lab) |
| SourceLab AI | Can a generated lesson prove its claims came from the source? | [open repository](https://github.com/iconbaypark2900/sourcelab_ai_production_scaffold) |
| Quantum Hybrid Optimization | Does the quantum path beat its classical baseline, and when? | [open repository](https://github.com/iconbaypark2900/quantum_hybrid_research_optimization_lab) |

<details>
<summary>Details on these four systems</summary>

### Satellite Tracker

**Real-time orbital tracking, checked against JPL Horizons**

```text
Celestrak TLE feeds
→ SGP4 / SDP4 propagation
→ topocentric transform
→ 3D globe + ground tracks
→ pass prediction
→ validation against JPL Horizons
```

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

[Repository](https://github.com/iconbaypark2900/satellite-tracker) · [Validation methodology](https://github.com/iconbaypark2900/satellite-tracker/blob/main/docs/VALIDATION.md)

---

### Financial Alpha & Risk Research Lab

**A backtest engine whose design goal is disbelief**

```text
strategy hypothesis
→ purged, embargoed cross-validation
→ global trial counter (multiple-testing budget)
→ protected holdout
→ null-result benchmark
→ gate decision
→ run record
```

| Inspect | Evidence |
| --- | --- |
| Primary design goal | Not finding strategies — making the strategies it finds **believable** |
| Multiple testing | A global trial counter spanning runs (FR-08, FR-15), so the search itself is accounted for |
| Holdout | Protected holdout enforced by the harness (FR-10 – FR-12) |
| Null benchmark | Null-result benchmark as an acceptance criterion (FR-16) |
| Cross-validation | Purged and embargoed splits (FR-14) — no leakage across the embargo |
| Position sizing | Kelly returns an **exposure, not a direction** |
| Experiment log | SQLite, chosen over MLflow and ratified as a decision rather than a default |
| Honest limit | Partial fills need order-book depth this project does not have — the limitation is **pinned by a test**, not left to be discovered |
| Verdict | Trustworthy backtests. Explicitly not a live trading system |

[Repository](https://github.com/iconbaypark2900/financial_alpha_risk_research_lab)

---

### SourceLab AI

**Generated lessons that show where their claims came from**

```text
approved sources
→ source pack
→ lesson generation
→ word-overlap check against the source
→ rubric-scored answers
→ adaptive next step
→ release gate · SBOM · attestation
```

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

[Repository](https://github.com/iconbaypark2900/sourcelab_ai_production_scaffold)

---

### Quantum Hybrid Research & Optimization Lab

**A comparison harness where the classical baseline never leaves the table**

```text
one problem definition
→ exact and heuristic classical solvers
→ QAOA on a simulator
→ error mitigation
→ comparison
```

| Inspect | Evidence |
| --- | --- |
| Hybrid algorithm | QAOA for Max-Cut and portfolio selection, built from the same problem definition the classical solvers get |
| Classical baselines | An exact solver checked against brute force, a greedy search and simulated annealing |
| Error mitigation | Zero-noise extrapolation, in agreement with Mitiq |
| Evaluation | Comparative — the quantum result is reported beside the classical baseline it must beat |
| Repeatability | The same seed gives the same quantum numbers on every run |
| Honest limit | QAOA does not beat the exact solver here, and every circuit runs on a simulator |
| Verdict | An honest comparison harness. Quantum results are claims to be checked, not conclusions |

[Repository](https://github.com/iconbaypark2900/quantum_hybrid_research_optimization_lab)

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
flowchart LR
    Q["Research question"] --> E["EVO-X2<br/>APIs · dashboards · lightweight runs"]
    Q --> D["DGX Spark<br/>embeddings · graph ML · simulation"]
    E --> A["Inspectable artifacts<br/>results · reports · closeout"]
    D --> A
```

| Workstation | Role |
| --- | --- |
| NVIDIA DGX Spark | Embeddings, graph ML, quantum simulation, digital-twin workloads, and local model serving |
| GMKtec EVO-X2 | APIs, dashboards, orchestration, documentation, and lightweight experiments |

## Core tools

**Languages:** Python, TypeScript, Java, SQL  
**ML / data:** PyTorch, scikit-learn, TensorFlow, NetworkX, PyKEEN  
**Quantum:** Qiskit, PennyLane, CUDA-Q  
**Systems:** FastAPI, Next.js, Docker, PostgreSQL, pgvector, Neo4j, Qdrant  
**Simulation:** NVIDIA Isaac Sim, Omniverse Replicator, Isaac Lab  
**Operations:** GitHub Actions, local model endpoints, DGX Spark, EVO-X2

---

I am interested in research engineering where reproducibility, honest evaluation, and system reliability matter as much as the model.
