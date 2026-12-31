# synthesis.md

Cross-combo synthesis. Updated only by task (d).

## State after run 2 (v6, combos B + C + D surveyed)

Four combos have now been surveyed at least once: combo-A under v4
(run 1), combos B/C/D under v6 (run 2). The system's reduction-worthy
primitives so far:

### L1 (reliability physics)

- **Physics-informed health indicator** (combo-A, arXiv:2412.11967).
  `health_indicator(sensor_window) → (score, uncertainty)` grounded in
  a physics-prior residual, no labelled failure corpus required.
- **In-sensor encoding** (combo-D, arXiv:2505.02256). `in_sensor_encode
  (raw_cis_frame) → compact_repr`. The encoder lives on a logic chip
  bonded to a CMOS image sensor; the raw frame never leaves the die.
- **TEE-sealed inference** (combo-D, arXiv:2502.15012). `seal_in_enclave
  (fn, data) → (output, sgx_quote)`. Hardware root of trust for L1's
  output before it crosses a wire.

### L2 (entropy / slack buffer)

- **Projected slack budget** (combo-C, arXiv:2501.14334). `projected_slack
  (scenario, horizon) → budget_vector`. Derives a non-essential-want
  allocation ceiling from LCA-projected impacts, not from prices.
- **16-dim impact vector** (combo-C, arXiv:2509.00093). `resource_draw
  (node) → vector` with cradle-to-gate inventory primary data. The slack
  budget and the vote weight share this vocabulary.

### L3 (physical consensus)

- **Peer-ranked, reputation-weighted aggregation** (combo-A,
  arXiv:2510.24801). Vote weight is reputation, not token stake.
- Open: **binding vote weight to a measured physical quantity** is
  still unattested across combos A + C + D. This is the biggest
  remaining architectural gap. Combo-C's impact vector supplies the
  measurement; nothing published wires it into the vote.

### L1 × L3 bridges

- **Encoded-not-raw crosses the wire** (combo-D, 2.2 + 2.3). What the
  link carries is the encoded representation (OASIS) or the pipelined
  partial inference (MMEdge), never the raw sensor stream.
- **Sealed-not-plain crosses the wire** (combo-D, 2.1). The output is
  SGX-signed; the host OS is not in the trust path.
- **Still missing**: **uncertainty-labelled, sealed, bandwidth-bounded,
  under-energy-budget sensor-local verdict as a single primitive.**
  Combo-D rejected candidate 2606.23001 (EnerInfer — energy-aware
  on-device inference) and combo-A's open question about "signable
  PHM output" both point at the same gap.

## Direction read

After two runs, the premise that the stack can be assembled from
existing engineering parts is **more supported, not less**: the
measurement vocabulary exists (combo-C LCA/impact vector), the
near-sensor compute exists (combo-D in-sensor + pipelined), the root
of trust exists (combo-D TEE), and the peer-ranked consensus exists
(combo-A Fortytwo). What is still missing is the *integration*
primitive that fuses them. This is a design problem, not a research
blocker.

The sociology side (combo-B) remains insufficient under available
tools; the hypothesis's "trust substrate" axis is therefore not yet
evaluated from the demand side (who wants the system and why). This
asymmetry is itself a finding — the engineering substrate is further
along than the social substrate in what this environment can read.

## Open questions (carry forward)

- Can an on-device uncertainty estimator (e.g. QUTE-style, arXiv:2404.
  12599 — out-of-window in run 2) run **inside** a TEE and emit a
  sealed `(verdict, uncertainty)` tuple? Combo-D run 2 found the
  three pieces separately but not jointly.
- Is there a published consensus protocol whose vote weight is bound
  to a measured physical quantity (exergy, LCA impact vector, MTBF)?
  Not attested after combos A + C + D. Search cs.GT direct next run.
- Can the Sarafu-style community-currency topology (arXiv:2409.13674,
  combo-B rejected) be re-cast as a direct-measurement-weighted
  exchange network rather than a scrip-weighted one? Would convert
  combo-B's rejected candidate into a combo-C-aligned primitive.
