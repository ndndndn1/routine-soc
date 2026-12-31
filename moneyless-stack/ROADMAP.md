# ROADMAP

## Changelog — "since last run, the system can additionally do …"

- **2026-12-31 / run 2 (v6 bootstrap, combos B+C+D)**:
  - Routine switched from v4 to **v6**. `ROUTINE.md` rewritten.
    Reference directories renamed to v6 names:
    - `combo-B-zmc-slack` → `combo-B-cost-surplus`
    - `combo-C-sustainability-dlt` → `combo-C-priority-from-measurement`
    - `combo-D-physical-ai-substrate` → `combo-D-near-sensor-judgment`
    - `combo-A-physics-consensus` kept (run-1 record; v6 combo-A
      keyword list overlaps substantively with the v4 search it
      performed, so this run does not re-execute combo-A).
  - **combo-B surveyed; 0 adopted. 근거 부족.** HF corpus is
    CS/ML-dominated and the routine's named primary tools for combo-B
    (Scopus, SSRN, Google Scholar) are not available in this execution
    environment. Closest miss: arXiv:2610.08737 (PhoneBot — OSHW
    humanoid reusing smartphones), score 2.0. Off-arXiv candidates
    (Keirsbilck & Dalhammar 2026 on EU Right-to-Repair Directive;
    Roskladka 2025 on Design-for-Repair) logged for a Scopus-enabled
    re-run.
  - **combo-C surveyed; 2 adopted** at ≥ 2.5 (both LCA-anchored, with
    charitable partial-match scoring that is flagged in the INDEX):
    arXiv:2509.00093 (Falk, Luccioni et al. — cradle-to-grave LCA of
    A100 GenAI training, 16 impact categories) and arXiv:2501.14334
    (Desroches et al. — corporate AI-portfolio LCA, "Return on
    Environment" metric). Exergy / thermoeconomics / DPP / QV
    subfields are **unattested in HF corpus** — Scopus re-run advised.
  - **combo-D surveyed; 3 adopted** at ≥ 2.5: arXiv:2502.15012
    (GNNVault — Edge GNN Inference inside Intel SGX TEE; strict 2.5),
    arXiv:2510.25327 (MMEdge — on-device multimodal inference with
    pipelined sensing/encoding; charitable 2.5), arXiv:2505.02256
    (OASIS — in-sensor computing autoencoder on CIS + logic-chip
    package; charitable 2.5). The "signed physical measurement"
    primitive remains unattested as a single artifact.
  - No code changes. No physical link opened.

- **2026-04-18 / run 1 (task a, combo-A, under routine v4)**: System
  now has a literature baseline for L1 × L3 (physics-grounded
  maintenance consensus). Three papers adopted into
  `references/combo-A-physics-consensus/INDEX.md`. No code changes.
  No physical link opened.

## Open work queue (after run 2)

1. **Stub nodes** (task b — one paper → one node) — queue in priority
   order:
   1. `nodes/l1-reliability/phm/` reducing **arXiv:2412.11967**
      (combo-A — PINN-based engine health monitoring) to a 30-line
      `health_indicator(sensor_window) → (score, uncertainty)`.
   2. `nodes/l1-reliability/in-sensor-encode/` reducing
      **arXiv:2505.02256** (combo-D — OASIS) to an
      `in_sensor_encode(raw_cis_frame) → compact_repr` stub.
   3. `nodes/l1-reliability/tee-seal/` reducing **arXiv:2502.15012**
      (combo-D — GNNVault) to a `seal_in_enclave(fn, data) → (output,
      sgx_quote)` wrapper (SGX dependency gated behind a feature
      flag).
   4. `nodes/l3-consensus/peer-rank/` reducing **arXiv:2510.24801**
      (combo-A — Fortytwo) to a reputation-weighted pairwise-ranking
      aggregator.
2. **Draft physical links** (task c):
   1. `PHYSICAL_LINK: l1-reliability ↔ l3-consensus` citing
      **arXiv:2510.03807** (combo-A — 6G Digital Twin for industrial
      bearing fault detection). Status `proposed`.
   2. `PHYSICAL_LINK: l1-reliability.in-sensor-encode ↔
      l1-reliability.tee-seal` citing **arXiv:2505.02256** and
      **arXiv:2502.15012**. Status `proposed`; closes the "encoded,
      not raw, crosses the wire" story.
3. **Re-run combo-B** from a Scopus / SSRN / Google-Scholar enabled
   session; combo-B is sociology-anchored and the current environment
   cannot read its venues. Keep this open until it lands.
4. **Re-run combo-C** targeting the exergy / thermoeconomics / DPP /
   QV gap from a Scopus-enabled session. These subfields are not on
   HF.

## Direction cues (sociology side, not code triggers)

From combo-B web-search surface (not adopted):
- EU **Right to Repair Directive** (Keirsbilck & Dalhammar 2026) is
  the current regulatory substrate for part of hypothesis (b). Its
  limited real-world effect, as the paper claims, suggests the
  moneyless stack should not rely on regulatory pressure alone — a
  designed-in repair affordance (OSHW-style, like PhoneBot) is
  closer to the system's own leverage.
- **Jevons' paradox in AI** (Luccioni, Strubell, Crawford 2025,
  arXiv:2501.16548) frames the risk that efficiency gains at L1 are
  absorbed by non-essential-want expansion without L2 slack
  enforcement. Reinforces hypothesis (b) as a necessary L2 role, not
  an emergent effect.

These two shape ROADMAP direction only; they do **not** justify any
engineering link (routine rule: sociology refs are inadmissible in
`PHYSICAL_LINKS.md`).

## Not yet explored (post run 2)

- Exergy / thermoeconomics / extended-exergy-accounting literature
  for combo-C (unreachable here).
- Right-to-repair / design-for-repair policy literature for combo-B
  (unreachable here).
- `cs.CR` remote-attestation papers specifically (HF slice returned
  zero hits).
- Energy-harvesting WSN proper (combo-D flagged as low confidence).

## Invariants

- Sociology papers do not trigger code changes (ROADMAP only).
- Engineering paper : node code / link : 1-to-1.
- Stub containers must `docker compose up` cleanly before any feature
  is added on top.
- Default deny on inter-node links: sociology refs can never justify
  a link in `PHYSICAL_LINKS.md`.
