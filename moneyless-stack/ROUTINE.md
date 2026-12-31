# ROUTINE

Driven by **Research Routine v6**. The full prompt lives in the session's
scheduled task configuration (not in-repo).

## Goal

Incrementally build a self-sufficient system of minimum maintenance cost.

- **Sociology papers** → direction (updates `ROADMAP.md` only, no code trigger).
- **Engineering papers** → executable parts (become node code via task b).

## Core hypothesis

Money is a stand-in for trust. If (a) physical reliability of the
production substrate is high enough, (b) surplus resources can be
allocated to non-essential wants within a recoverable range, and
(c) resource-priority consensus is derived directly from physical
measurements — then the mediating function of money becomes surplus.

## Combo structure (v6)

- **combo-A — Physics reliability → consensus input**
  (PHM, PINN, condition monitoring, digital twin for maintenance,
  federated prognostics, aleatoric UQ, sensor attestation)
- **combo-B — Marginal-cost reduction → non-essential-want absorption**
  (right to repair, design for repair/disassembly, circular economy,
  OSHW, fab lab, time-use survey, non-market work, post-growth, time banking)
- **combo-C — Physical measurement → resource priority**
  (extended exergy accounting, exergoeconomics, LCA, MFA, thermoeconomics,
  ecological footprint, supply-chain traceability, digital product passport,
  quadratic voting, uncertainty-weighted decision making)
- **combo-D — Judgment moved near the sensor**
  (TinyML, on-device / edge / in-sensor / near-sensor inference,
  sensor fusion, on-device UQ, energy-harvesting WSN, TEE, remote attestation)

## Search strategy — multi-match pooling

1. Search each keyword individually (per combo).
2. Pool results across the combo's keywords.
3. For each pooled paper, count how many of the combo's keywords
   appear in title+abstract. Full phrase = 1.0, partial = 0.5.
4. Adopt only papers with ≥ 2 matched keywords **and** total ≥ 2.5.
5. Dedup within and across combos by DOI / arXiv ID.

Matching rules: case-insensitive; hyphen/space interchangeable;
singular/plural interchangeable.

## Constraints

- Publication window: last 2 years.
- Tool priority per combo (primary tool noted in the keyword lists above).
- Insufficient evidence → record "근거 부족". No speculation.
- A paper need not directly assert the hypothesis to qualify; it must
  be a reducible part of the system.

## Layer stack (carried from v4)

- L1 Reliability Physics   — physically reliable production substrate
- L2 Entropy Buffer        — allocation of surplus to non-essential wants
- L3 Physical Consensus    — distributed consensus directly off measurements

## Default deny

All inter-node communication is **closed by default**. A link opens only
after a physical basis is justified in `PHYSICAL_LINKS.md` with ≥ 1
engineering reference. Sociology papers never justify a link.

## Loop until done

v6 runs loop until all four combos have an INDEX.md populated at least once.
