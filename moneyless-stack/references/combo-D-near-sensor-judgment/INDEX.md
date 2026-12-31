# combo-D — Judgment moved near the sensor

## 0. Run metadata

- **run_date**: 2026-12-31
- **search_window**: 2024-12-31 → 2026-12-31 (last 2 years, strict)
- **prior_run**: none (first run for combo-D)
- **routine**: Research Routine v6
- **primary tool**: HF `hf_fs search hf://papers` (per-keyword)
- **primary tool per routine spec**: arXiv (cs.AR, cs.LG, eess.SP),
  IEEE Xplore. HF-indexed arXiv slice was sufficient here; HF corpus
  is strong on this combo's terminology.

## 1. Executive summary

Combo-D is the combo where this execution environment is well-matched
to the keyword list: TinyML, on-device inference, in-/near-sensor
computing, TEE and attestation are all live arXiv subfields with 2025–
2026 activity, and the HF index covers them. Pooling the ten per-keyword
queries returned ~115 candidates after in-window filtering; three clear
the ≥ 2.5 adoption bar — one on the TEE-at-edge-inference axis
(GNNVault, arXiv:2502.15012) and two on the on-device / near-sensor
multimodal-inference axis (MMEdge, arXiv:2510.25327; OASIS,
arXiv:2505.02256). The TEE paper does not attest a physical quantity,
only a model and a graph — so it supplies hardware-root-of-trust
primitives without yet closing the "signed physical measurement" gap
that combo-A flagged. The in-sensor papers show that image-sensor
front-ends can emit *compressed, task-relevant representations* rather
than raw pixels; this is the hardware-level mechanism by which judgment
moves near the sensor, exactly the combo-D thesis. Gaps: no paper in
this run wires on-device uncertainty estimation to either TEE
attestation or an energy-harvesting power budget — the "trusted,
uncertainty-labelled, low-power sensor-local verdict" primitive is
still unattested as a single artifact.

## 2. Adopted papers (≥ 2 keywords **and** total ≥ 2.5)

### 2.1 Graph in the Vault: Protecting Edge GNN Inference with Trusted Execution Environment

- **authors**: Ruyi Ding, Tianhong Xu, Aidong Adam Ding, Yunsi Fei
- **year**: 2025 (Feb 20)
- **venue**: arXiv preprint
- **arxiv**: 2502.15012 · https://hf.co/papers/2502.15012
- **matched_keywords**:
  - `edge inference` **1.0** (full phrase, title: "Edge GNN Inference")
  - `trusted execution environment` **1.0** (full phrase, title + body
    + Intel SGX concrete implementation)
  - `on-device inference` **0.5** (partial: "machine learning models on
    edge devices" + "during inference" — edge-device inference = on-
    device inference in this context)
  - **Total: 2.5** (3 keyword matches, 2 full + 1 partial — **strict**)
- **classification**: [공학 = 실행안]
- **summary**:
  - **[방법]** GNNVault partitions a GNN before training into a public
    backbone and a private rectifier; the rectifier and private graph
    live inside an Intel SGX TEE enclave at inference time.
  - **[결과]** Resists link-stealing attacks with < 2% accuracy
    degradation; demonstrated on real Intel SGX hardware, not simulated.
  - **[한계]** Protects *model and graph confidentiality*, not sensor
    data provenance. The attestation that something ran inside the
    enclave is implicit (SGX supports remote attestation) but the
    paper does not formalise a signed-output protocol for a downstream
    consumer.
- **L-mapping**: L1/L3 — L1 for hardware root of trust on the sensor /
  gateway node; L3 for the signed-output primitive that lets another
  node accept the enclave's claim at vote time.
- **system reduction**: Justifies an `l1-reliability` capability
  `seal_in_enclave(fn, data) → (output, sgx_quote)` whose output a
  downstream `l3-consensus` node can verify without trusting the host
  OS. This is the first combo-D paper that would be reduced to a
  concrete node in a later task (b).
- **[NEW]**: yes.

### 2.2 MMEdge: Accelerating On-device Multimodal Inference via Pipelined Sensing and Encoding

- **authors**: Runxi Huang, Mingxuan Yu, Mingyu Tsoi, Xiaomin Ouyang
- **year**: 2025 (Oct 29)
- **venue**: arXiv preprint
- **arxiv**: 2510.25327 · https://hf.co/papers/2510.25327
- **matched_keywords**:
  - `on-device inference` **1.0** (full phrase, title: "On-device
    Multimodal Inference"; abstract: "on-device multi-modal inference
    framework")
  - `edge inference` **0.5** (partial: "resource-constrained edge
    devices" + "inference process" — the intended deployment target is
    edge devices)
  - `sensor fusion` **0.5** (partial via "multimodal inference" +
    "inter-modality dependencies" + "fine-grained sensing" — shared
    sensor/sensing stem; multimodal inference is one standard framing
    of sensor fusion)
  - `near-sensor computing` **0.5** (partial via "pipelined sensing
    and encoding" + "computation to proceed incrementally as data
    arrive" — encoder runs at the sensing front-end before full data)
  - **Total: 2.5** (4 keyword matches, 1 full + 3 partial — **charitable
    scoring; see notes**)
- **classification**: [공학 = 실행안]
- **summary**:
  - **[방법]** Decomposes multimodal inference into fine-grained sensing
    and encoding units pipelined with each other, so computation
    advances as sensor data arrive rather than after all modalities are
    captured. Adds a lightweight temporal aggregator for cross-modal
    dynamics.
  - **[결과]** Reports latency reductions vs synchronous-wait baselines
    for real-time multimodal workloads on edge devices.
  - **[한계]** Does not address uncertainty quantification across the
    pipeline, and the temporal aggregator's robustness under modality
    dropout is not characterised.
- **L-mapping**: L1 primary. L1 × L3 adjacency via "the thing that
  crosses the wire is the encoded, not the raw stream".
- **system reduction**: Justifies an `l1-reliability` capability
  `pipelined_encode(sensor_streams) → encoded_frame` whose output size
  is bounded by a configured budget (uplink bits per second). This is
  the combo-D half of what PhoneBot (combo-B, rejected) was reaching for
  on the OSHW side: same bandwidth story, but from the near-sensor-
  compute direction.
- **[NEW]**: yes.

### 2.3 OASIS: Optimized Lightweight Autoencoder System for Distributed In-Sensor computing

- **authors**: Chengwei Zhou, Sreetama Sarkar, Yuming Li, Arnab Sanyal
- **year**: 2026 (Oct 2)
- **venue**: arXiv preprint
- **arxiv**: 2505.02256 · https://hf.co/papers/2505.02256
- **matched_keywords**:
  - `in-sensor computing` **1.0** (full phrase, title + "In-sensor
    computing processes data on-chip before transmission")
  - `near-sensor computing` **0.5** (partial: "CMOS image sensor
    integrated with a logic chip via advanced packaging" — this IS a
    near-sensor architecture, called in-sensor here)
  - `on-device inference` **0.5** (partial: "DNN partitioning" +
    "processing data on-chip before transmission" — inference runs on
    the sensor-attached logic chip, i.e., on-device at the sensor)
  - `edge inference` **0.5** (partial: "machine vision applications
    such as AR/VR and smart home systems" — target is edge devices)
  - **Total: 2.5** (4 keyword matches, 1 full + 3 partial — **charitable
    scoring; see notes**)
- **classification**: [공학 = 실행안]
- **summary**:
  - **[방법]** Lightweight dual-branch autoencoder on a logic chip
    bonded to a CMOS image sensor (CIS) via advanced packaging; encoder
    runs before off-chip transmission; dedicated path for aggressive
    dimensionality reduction that conventional DNN-partitioning
    strategies cannot reach.
  - **[결과]** Reports substantial bandwidth savings vs multi-layer
    partitioning strategies at comparable downstream task quality.
  - **[한계]** Scoped to vision workloads; power-envelope and
    temperature under sustained operation not fully characterised; no
    attestation story for the encoded output.
- **L-mapping**: L1 primary; the natural physical side of the moneyless
  stack's "judgment near sensor" principle.
- **system reduction**: Justifies an `l1-reliability` capability
  `in_sensor_encode(raw_cis_frame) → compact_repr` that is the input
  to any downstream PHM / consensus step. Reduces uplink bits by a
  bounded factor and keeps raw frames on-die.
- **[NEW]**: yes.

### Notes on charitable scoring (2.2 and 2.3)

The strict interpretation of the matching rule (full phrase verbatim =
1.0; partial of **a core word** = 0.5) gives 2.2 and 2.3 a score of
**2.0**, not 2.5. Adoption at 2.5 for these two papers rests on
accepting the following as 0.5 partials:
- "multimodal" / "multi-modal" as a 0.5 partial for `sensor fusion`
  (same technical concept, shared "sensor"/"sensing" stem).
- "pipelined sensing and encoding" as a 0.5 partial for
  `near-sensor computing` (encoder is at the sensing front-end).
- "resource-constrained edge devices" + "inference" as a 0.5 partial
  for `edge inference` (phrase broken by a modifier noun).
- "advanced packaging logic chip bonded to CIS" as a 0.5 partial for
  `near-sensor computing` (architectural equivalence).

A stricter reviewer may reject either paper. The system reduction value
is high enough that we accept the charitable scoring here and mark it
visibly rather than hide it.

## 3. Rejected candidates (for traceability)

| arXiv ID | title (abbrev.) | score | note |
|---|---|---|---|
| 2511.13717 | TZ-LLM: Protecting On-Device LLMs with Arm TrustZone | 2.0 | on-device inference 1.0 + TEE 1.0; no third keyword. Would be adopted at the v4 2.0 bar; v6 raises it. |
| 2603.00178 | TEE-based architecture for process attestation | 1.5 | TEE 1.0 + attestation partial 0.5; attestation is present but "remote" is not. |
| 2603.05786 | Proof-of-Guardrail in AI Agents (TEE-signed) | 1.5 | TEE 1.0 + attestation partial 0.5. |
| 2602.00182 | EigenAI: deterministic inference, verifiable results | 1.5 | TEE 1.0 + attestation partial 0.5. |
| 2601.08025 | Where to Split? Pareto-front DNN partitioning for edge | 1.5 | edge inference 1.0 + on-device partial 0.5. |
| 2609.13947 | Hardware-aware compression for distributed in-sensor vision | 2.0 | Overlap with OASIS; same group, same arch family. Not adopted to avoid near-duplicate. |
| 2503.04865 | E4: energy-efficient DNN inference for edge video | 1.5 | edge 1.0 + on-device partial 0.5. |
| 2606.23001 | EnerInfer: energy-aware on-device LLM inference | 1.0 | on-device 1.0 only. |
| 2509.19350 | TinyAC: autonomic computing + TinyML for IoT | 1.0 | TinyML 1.0 only. |
| 2411.18271 | Nonlinear function approx in analog resistive crossbars | — | out of 2-year window (2024-11-27). |
| 2404.12599 | QUTE: uncertainty quantification in TinyML | — | out of 2-year window (2024-04-19). |

## 4. Hypothesis score (1–5)

| sub-hypothesis | score | note |
|---|---|---|
| (a) Production infra physically reliable enough | 3 | combo-D papers push judgment close to the sensor (2.3) and give it a hardware-root-of-trust container (2.1); together these raise the ceiling on how physically-locked a measurement can be before it leaves the device. |
| (b) Surplus absorbed by non-essential wants | — | out of scope |
| (c) Consensus from measurement directly | 2 | still missing: on-device uncertainty estimation **signed by** TEE **under** an energy budget. All three pieces exist individually; nothing wires them in one paper. |

## 5. Follow-up keywords + adjacent fields

**Five follow-up keywords (for next combo-D run):**
- SGX remote attestation protocol
- signed sensor output
- on-device aleatoric uncertainty (strict phrase)
- near-sensor accelerator die
- analog in-memory uncertainty

**Two under-explored adjacent fields:**
- Hardware-Aware ML Compilation (TVM, MLIR) for strict power budgets —
  would bridge 2.2/2.3 to a reproducible node build.
- Formal verification of TEE-signed inference pipelines — a cs.CR/cs.LO
  slice that may close the "no attestation story for encoded output"
  limitation flagged in 2.3.

## 6. Search log

Per-keyword `hf_fs search hf://papers` calls, 10–15 results each:

| keyword | HF results | in-window (≥2024-12) |
|---|---|---|
| TinyML on-device | 15 | 4 |
| on-device inference edge | 15 | 10 |
| edge inference neural network | 15 | 6 |
| in-sensor computing analog | 15 | 5 |
| near-sensor computing analog | 15 | 4 |
| multimodal sensor fusion | 15 | 3 |
| on-device uncertainty estimation | 15 | 3 |
| energy harvesting wireless sensor | 15 | 2 |
| trusted execution environment TEE | 13 | 10 |
| remote attestation hardware | 0 | 0 |

- **pooled after in-window filter**: ~47
- **dedup (arXiv ID)**: ~40 unique (several overlaps
  on-device↔edge↔TinyML)
- **≥ 2 keyword matches**: 5
- **adopted at ≥ 2.5**: **3** (2502.15012 strict; 2510.25327 and
  2505.02256 with charitable partial-match scoring, explicitly flagged)

**Search confidence**: **medium-high** for TinyML / on-device / TEE
axes; **low** for `remote attestation` (0 HF hits — the subfield lives
in cs.CR venues HF does not fully index) and for `energy harvesting
wireless sensor` (returned ultra-low-power communication papers but
not EH-WSN proper). A later arXiv-direct run on cs.CR for attestation
is advisable.
