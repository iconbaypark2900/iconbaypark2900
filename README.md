# Jonathan Beale

### Research systems for orbital tracking, clinical evidence, quantitative finance, AI governance, and quantum computing

I build systems that make their own evidence inspectable. A result should lead to a dataset, configuration, benchmark, decision record, structure file, circuit, validation report, or preserved failure.

Every highlighted project below is public.

![Public systems evidence map](assets/public-systems-map.svg)

## Project index

| No. | System | Question | Repository |
| ---: | --- | --- | --- |
| 01 | Satellite Tracker | Do the predicted orbital positions match an external reference? | [open repository](https://github.com/iconbaypark2900/satellite-tracker) |
| 02 | Warehouse Digital Twin | Which robot-fleet policy performs best before touching a real floor? | [open repository](https://github.com/iconbaypark2900/warehouse-digital-twin) |
| 03 | Liaison | How should independent AI executors be governed and reviewed? | [open repository](https://github.com/iconbaypark2900/liaison-agentSystem) |
| 04 | Quantum Sensing Earth | Can gravity-derived water-mass data support a reproducible sensing workflow? | [open repository](https://github.com/iconbaypark2900/quantum-sensing-earth) |
| 05 | Secure AI Data Governance | May this principal take this action on this data, right now? | [open repository](https://github.com/iconbaypark2900/secure_ai_data_governance_control_plane) |
| 06 | Financial Alpha & Risk Lab | Are these backtest results believable, or merely profitable? | [open repository](https://github.com/iconbaypark2900/financial_alpha_risk_research_lab) |
| 07 | Medical Evidence Graph | Can clinical evidence be graphed and analysed with citations intact? | [open repository](https://github.com/iconbaypark2900/medical_evidence_graph_outcomes_lab) |
| 08 | SourceLab AI | Can a generated lesson prove its claims came from the source? | [open repository](https://github.com/iconbaypark2900/sourcelab_ai_production_scaffold) |
| 09 | Quantum Hybrid Optimization | Does the quantum path beat its classical baseline, and when? | [open repository](https://github.com/iconbaypark2900/quantum_hybrid_research_optimization_lab) |

---

## 01 / Satellite Tracker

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
| Angular agreement | Median **0.005° all-sky**, **0.039° during passes** over 48h — roughly a tenth of a Moon-width |
| Range agreement | **0.4 km median** slant range, inside SGP4's own 1–3 km error envelope |
| Pass timing | **12 / 12 culminations** matched within the 1-minute sampling grid |
| Error growth | Documented against TLE age, and per-satellite epoch age is surfaced in the UI rather than hidden |
| Data sources | Celestrak as primary, AMSAT and r4uab as build-time cache mirrors, SATCAT for metadata |
| Stack | Next.js 15 App Router, Three.js + React Three Fiber, satellite.js (SGP4/SDP4), Zustand |
| Verdict | Accuracy is stated against an external standard and reproducible by command — not asserted |

[Repository](https://github.com/iconbaypark2900/satellite-tracker) · [Validation methodology](https://github.com/iconbaypark2900/satellite-tracker/blob/main/docs/VALIDATION.md)

---

## 02 / Warehouse Digital Twin

**Decision workbench for robot-fleet policies**

```text
warehouse layout + order demand
→ fleet and dispatch policy
→ route and conflict simulation
→ replay
→ bottleneck and ROI scoring
→ baseline / optimized comparison
→ experiment report
```

| Inspect | Evidence |
| --- | --- |
| Scenario controls | Robot count, speed, demand, zones, racks, lanes, and dispatch policy |
| Policies | Nearest-available, balanced utilization, collision-aware, priority-first, and zone-based |
| Simulation | Order queues, robot paths, traffic, conflicts, reservations, pickups, and deliveries |
| Evaluation | Throughput, backlog, late orders, bottlenecks, goal scoring, and ROI |
| Research workflow | Versioned scenarios, baseline vs. optimized runs, notes, exports, and PDF reports |
| NVIDIA path | Isaac Sim, Replicator, and Isaac Lab export packages |
| Verdict | A policy-testing environment; physical-floor performance still requires real operational validation |

[Repository](https://github.com/iconbaypark2900/warehouse-digital-twin) · [Backend API](https://github.com/iconbaypark2900/warehouse-digital-twin/tree/main/backend) · [Frontend workbench](https://github.com/iconbaypark2900/warehouse-digital-twin/tree/main/frontend)

---

## 03 / Liaison

**Local-first human-in-the-loop agent control plane**

Liaison does not wrap coding agents into one opaque assistant. Claude Code, Codex, OpenCode, Hermes, and research workers remain independent executors. Liaison passes durable context and governs what moves forward.

```bash
liaison init task-001 "One focused goal"
liaison snapshot --show
liaison attach hermes --text "Implementation report"
liaison approve-artifact <outbox-file>
liaison validate --profile python
liaison close-task --summary "Task complete"
```

| Durable artifact | Purpose |
| --- | --- |
| Task brief | Defines one bounded objective |
| Context snapshot | Preserves the state given to an executor |
| Outbox report | Records raw agent output |
| Approval / rejection | Keeps the human decision explicit |
| Validation summary | Connects checks to the produced artifact |
| Closeout record | Preserves result, limitation, and handoff |

[Repository](https://github.com/iconbaypark2900/liaison-agentSystem) · [Integrated operator model](https://github.com/iconbaypark2900/liaison-agentSystem/blob/main/docs/integrated-operator-model.md) · [Architecture](https://github.com/iconbaypark2900/liaison-agentSystem/blob/main/docs/architecture.md)

---

## 04 / Quantum Sensing Earth

**GRACE / GRACE-FO hydrology validation with sensing simulation**

```text
gravity-derived raster
→ provenance-preserving preprocessing
→ sensor simulation
→ detector comparison
→ spatial validation
→ basin and drought comparison
→ review artifacts
```

| Inspect | Evidence |
| --- | --- |
| Inputs | GRACE / GRACE-FO-style gravity grids, CRS, resolution, masks, and manifests |
| Validation | Detector comparison, calibration splits, spatial folds, confidence intervals |
| External context | USDM, GLDAS / TWS, basin summaries, and optional groundwater observations |
| Outputs | HTML report, JSON / CSV results, overlays, metrics, and artifact manifest |
| Scientific limit | Drought proxies are not direct groundwater truth |
| Verdict | Reproducible validation workflow; **not** a proven quantum groundwater detector |

[Repository](https://github.com/iconbaypark2900/quantum-sensing-earth) · [Scientific claims](https://github.com/iconbaypark2900/quantum-sensing-earth/blob/main/docs/SCIENTIFIC_CLAIMS.md) · [Data sources](https://github.com/iconbaypark2900/quantum-sensing-earth/blob/main/docs/DATA_SOURCES.md)

---

## 05 / Secure AI Data Governance Control Plane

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

## 06 / Financial Alpha & Risk Research Lab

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

## 07 / Medical Evidence Graph & Outcomes Lab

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

## 08 / SourceLab AI

**Generated lessons that have to prove where their claims came from**

```text
approved sources
→ source pack
→ lesson generation
→ citation-grounding verification
→ rubric-scored answers
→ adaptive next step
→ release gate · SBOM · attestation
```

| Inspect | Evidence |
| --- | --- |
| The claim it refuses to make | SourceLab does **not** claim perfect correctness — it claims grounding is verified and scoring is visible |
| Grounding | Every generated claim checked back against the approved source |
| Scoring | Learner answers scored against a rubric the learner can read |
| Golden evals | 45 cases on the `pqc_v1` pack, runnable as a command |
| Release gate | `verify-release --strict` must pass before a release is a release |
| Supply chain | Release bundle, checksums, SBOM and build attestation |
| Interface | Next.js Run Studio over a local-first Python core |
| Verdict | Correctness is not claimed. Verifiability is — and the gate enforces it |

[Repository](https://github.com/iconbaypark2900/sourcelab_ai_production_scaffold)

---

## 09 / Quantum Hybrid Research & Optimization Lab

**A comparison harness where the classical baseline never leaves the table**

```text
problem registration
→ classical baseline
→ quantum / hybrid execution
→ hyperparameter optimization
→ error mitigation
→ comparative evaluation
→ experiment record
```

| Inspect | Evidence |
| --- | --- |
| Hybrid algorithms | Quantum-classical optimization run against the same problem definition |
| Hyperparameter search | Evolutionary and Bayesian optimization over the hybrid pipeline |
| Error mitigation | Applied and recorded as part of the run, not assumed away |
| Evaluation | Comparative — the quantum result is reported beside the classical baseline it must beat |
| Provenance | Problem registration, run records, governance and observability paths |
| Honest limit | A registered problem and a completed run are not the same thing as an advantage |
| Verdict | An honest comparison harness. Quantum results are claims to be checked, not conclusions |

[Repository](https://github.com/iconbaypark2900/quantum_hybrid_research_optimization_lab)

---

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
    E --> L["Liaison<br/>context · approval · validation"]
    D --> L
    L --> A["Inspectable artifacts<br/>results · reports · closeout"]
```

| Workstation | Role |
| --- | --- |
| NVIDIA DGX Spark | Embeddings, graph ML, quantum simulation, digital-twin workloads, and local model serving |
| GMKtec EVO-X2 | APIs, dashboards, orchestration, documentation, and lightweight experiments |
| Liaison | Shared task packets, evidence, validation, approval, and closeout across both systems |

## Core tools

**Languages:** Python, TypeScript, Java, SQL  
**ML / data:** PyTorch, scikit-learn, TensorFlow, NetworkX, PyKEEN  
**Quantum:** Qiskit, PennyLane, CUDA-Q  
**Systems:** FastAPI, Next.js, Docker, PostgreSQL, pgvector, Neo4j, Qdrant  
**Simulation:** NVIDIA Isaac Sim, Omniverse Replicator, Isaac Lab  
**Operations:** GitHub Actions, local model endpoints, DGX Spark, EVO-X2

---

I am interested in research engineering where reproducibility, honest evaluation, and system reliability matter as much as the model.
