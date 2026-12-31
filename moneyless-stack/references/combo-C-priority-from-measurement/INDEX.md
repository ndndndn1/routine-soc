# combo-C — Physical measurement → resource priority

## 0. Run metadata

- **run_date**: 2026-12-31
- **search_window**: 2024-12-31 → 2026-12-31 (last 2 years, strict)
- **prior_run**: none (first run for combo-C)
- **routine**: Research Routine v6
- **primary tool attempted**: HF `hf_fs search hf://papers`, per-keyword
- **primary tool per routine spec**: Scopus / ScienceDirect
  (energy/environment journals), arXiv (cs.GT) — only the HF-indexed
  slice of arXiv was reachable here
- **fallback used**: web search (digital product passport topic)

## 1. Executive summary

Combo-C's technical keywords split into two camps: (i) exergy-centric
accounting (extended exergy accounting, exergoeconomics, thermoeconomics)
— these returned **0** results on HF, consistent with the subfield
living in engineering-ecology journals outside arXiv; and (ii) LCA-
and footprint-centric accounting plus supply-chain / passport / voting
mechanics — these returned results, but all skew to AI's own carbon
footprint rather than to physically grounded resource-priority
accounting in general. Two papers clear the ≥ 2.5 threshold under the
routine's "partial counts as 0.5" rule, both heavy-LCA: Falk, Luccioni
et al. (2025, arXiv:2509.00093) — a 16-impact-category cradle-to-grave
LCA of A100-based GenAI training — and Desroches et al. (2025,
arXiv:2501.14334) — a corporate-AI-portfolio LCA with a "Return on
Environment" metric. Neither lands a physical-measurement-to-priority
pipeline directly, but together they establish that the LCA/impact-
categories stack is the only measurement vocabulary this corpus offers
for combo-C's purpose. Exergy-grounded priority remains **unattested in
the reachable literature**; a later run against energy-and-environment
journals (Scopus) is needed before exergy can be put to use as a
system part.

## 2. Adopted papers (≥ 2 keywords **and** total ≥ 2.5)

### 2.1 More than Carbon: Cradle-to-Grave environmental impacts of GenAI training on the Nvidia A100 GPU

- **authors**: Sophia Falk, David Ekchajzer, Thibault Pirson, Etienne
  Lees-Perasso, Augustin Wattiez, Lisa Biber-Freudenberger,
  Alexandra Sasha Luccioni, Aimee van Wynsberghe
- **year**: 2025 (Aug 27)
- **venue**: arXiv preprint
- **arxiv**: 2509.00093 · https://hf.co/papers/2509.00093
- **matched_keywords**:
  - `life cycle assessment` **1.0** (full phrase: "multi-criteria life
    cycle assessment (LCA) of AI training")
  - `material flow analysis` **0.5** (partial via "minerals and metals
    depletion increases by 33%" — material flow framing of the result)
  - `ecological footprint accounting` **0.5** (partial via "non-carbon
    accounting" + "16 environmental impact categories")
  - `supply chain traceability` **0.5** (partial via "cradle-to-gate
    environmental impact distribution across the GPU components" +
    primary-data supply-chain tracing)
  - **Total: 2.5** (4 keyword matches, 1 full + 3 partial)
- **classification**: [공학 = 실행안]
- **summary**:
  - **[방법]** Multi-criteria LCA of BLOOM and GPT-4 training on the
    Nvidia A100 SXM 40GB GPU, 16 impact categories, primary-data
    cradle-to-gate inventory of GPU components.
  - **[결과]** Use phase dominates 11/16 categories (climate change
    96%); manufacturing dominates 5/16 (human toxicity cancer 99%,
    mineral-and-metal depletion 85%); primary data shifts
    minerals-and-metals depletion by 33% vs database-derived estimates.
  - **[한계]** Scoped to A100 training only; priority-selection among
    impact categories (which matters more?) is not derived from physics,
    left to policy.
- **L-mapping**: L2/L3. L3 for the priority-input side (impact vector
  can feed a weighted-vote), L2 for the slack-accounting side (knowing
  which category is tight constrains allocation).
- **system reduction**: Justifies a measurement vocabulary for an
  `l3-consensus` priority-vector input: a node can emit 16 orthogonal
  resource-draw channels (energy, water, mineral depletion, etc.)
  rather than a scalar "carbon". Candidate for a later task (b)
  reducing the paper to a fixed 16-dim `resource_draw(node) → vector`
  accessor, with units.
- **[NEW]**: yes.

### 2.2 Exploring the sustainable scaling of AI dilemma: A projective study of corporations' AI environmental impacts

- **authors**: Clément Desroches, Martin Chauvin, Louis Ladan, Caroline
  Vateau, Simon Gosset, Philippe Cordier
- **year**: 2025 (Jan 24)
- **venue**: arXiv preprint
- **arxiv**: 2501.14334 · https://hf.co/papers/2501.14334
- **matched_keywords**:
  - `life cycle assessment` **1.0** (full phrase: "Life-Cycle
    Assessment (LCA) expertise")
  - `supply chain traceability` **0.5** (partial via "AI value chain" +
    "coordinated efforts across the AI value chain" + "transparency
    from all actors of the value chain")
  - `ecological footprint accounting` **0.5** (partial via "estimate the
    environmental impact of a company's AI portfolio" + "Return on
    Environment" metric)
  - `material flow analysis` **0.5** (partial via "hardware fabrication
    and end-of-life processes")
  - **Total: 2.5** (4 keyword matches, 1 full + 3 partial)
- **classification**: [공학 = 실행안]
- **summary**:
  - **[방법]** Projective LCA-based methodology to estimate corporate AI
    portfolio environmental impact under IPCC scenarios, without needing
    full LCA expertise. Models hardware efficiency × usage growth ×
    grid mix out to 2030.
  - **[결과]** Large generative AI models consume up to 4600× more
    energy than traditional models. High-adoption scenario projects AI
    electricity use up by 24.4× by 2030. Hardware-only or model-only
    efficiency gains are shown to be insufficient in isolation.
  - **[한계]** Scenario-based, not measurement-based at the node level.
    The "Return on Environment" metric is advocated but not defined
    precisely enough to be a direct priority-vote input.
- **L-mapping**: L2/L3. L2 for slack-budget projection, L3 for the
  "Return on Environment"-style scalar that could weight a vote.
- **system reduction**: Justifies an L2 node whose first callable is
  `projected_slack(scenario, horizon) → budget_vector`: a bound on
  non-essential-want allocation derived from LCA-projected impacts, not
  from prices. Pairs naturally with 2.1's 16-dim measurement vector.
- **[NEW]**: yes.

## 3. Rejected candidates (near-miss, for traceability)

| arXiv ID | title (abbrev.) | score | note |
|---|---|---|---|
| 2606.10660 | Scope 3 Cat 1 methodology for AI inference GHG | 2.0 | 3 partial (accounting, footprint, supply-chain). Strong supply-chain traceability signal but no explicit LCA/MFA. |
| 2608.27716 | PCFBench — Product Carbon Footprint benchmark | 2.0 | footprint 0.5 + mass-conservation partial 0.5 + product 0.5 + supply-chain 0.5. |
| 2607.17122 | Scope3Trace — evidence-grounded Scope 3 extraction | 1.5 | supply-chain traceability 0.5 + footprint 0.5 + Scope-3 traceability 0.5. Exactly 2 partials, borderline — rejected. |
| 2601.21632 | Sustainable OSS AI: cumulative footprint tracking | 1.0 | footprint-accounting partial only. |
| 2509.21395 | E-Waste misclassification pattern recognition | 0.5 | material-flow partial via "scrap flow". |

## 4. Off-arXiv candidates (for a Scopus-enabled re-run)

- **Chalmers 2026 — Adopting Digital Product Passports in Supply
  Chains**: ABCDE model + sectoral review of DPP adoption.
- **IJPR 2025 — Blockchain-based DPP prototype for textiles**: eleven
  design principles.
- **Cardiff ORCA 2025 — DPP + blockchain for reverse supply chain**:
  system-dynamics model.

The digital-product-passport literature is genuinely alive in 2025–2026
but lives in journals not reachable here. A dedicated DPP + exergy
re-run from a Scopus-enabled session is advised.

## 5. Hypothesis score (1–5)

| sub-hypothesis | score | note |
|---|---|---|
| (a) Production infra physically reliable enough | — | out of scope |
| (b) Surplus absorbed by non-essential wants | 2 | 2.2's projection framework gives a slack budget, but priority-selection within it is still left to policy |
| (c) Consensus from measurement directly | 2 | LCA/impact-vector literature is now rich enough to produce a vote-input vector; still missing: a published consensus protocol that binds vote weight to one of these physical measures |

## 6. Follow-up keywords + adjacent fields

**Five follow-up keywords (for next combo-C run):**
- extended exergy (strict phrase)
- environmentally-extended input-output
- resource depletion indicator
- cradle-to-gate inventory data
- EU battery regulation passport

**Two under-explored adjacent fields:**
- Thermoeconomics / exergy costing in energy-systems engineering
  (reachable via Scopus, _Energy_ journal, Elsevier).
- `cs.GT` quadratic-voting mechanism-design papers — HF's slice did
  not surface them; arXiv direct search may.

## 7. Search log

| keyword | HF results | in-window (≥2024-12) |
|---|---|---|
| extended exergy accounting | 5 | 5 (all AI carbon accounting, not exergy) |
| exergoeconomics | 0 | 0 |
| life cycle assessment machine learning | 15 | 5 |
| material flow analysis | 15 | 4 |
| thermoeconomics | 0 | 0 |
| ecological footprint accounting | 15 | 4 |
| supply chain traceability blockchain | 15 | 4 |
| digital product passport | 15 | 2 (both off-topic — identity passports, data products) |
| quadratic voting mechanism | 15 | 1 (off-topic — game theory, not QV) |
| uncertainty-weighted decision making | 15 | 3 |

Extra queries (for coverage): "product carbon footprint LCA" (15),
"life cycle inventory environmental impact" (15), "exergy energy
analysis" (15, mostly cosmology), "critical minerals supply chain"
(15, mostly LLM-agent supply-chain optimization).

- **pooled after in-window filter**: ~35
- **dedup (arXiv ID)**: ~27 unique
- **≥ 2 keyword matches**: 7
- **adopted at ≥ 2.5**: **2** (2509.00093, 2501.14334)

**Search confidence**: **medium-low**. The LCA/footprint subfield is
well-represented on HF; the exergy / thermoeconomics / DPP / QV
subfields are effectively absent. Strict-phrase scoring would drop both
adoptions to 2.0; the ≥ 2.5 adoption rests on counting LCA-adjacent
language (value chain, cradle-to-grave, non-carbon accounting) as 0.5
partials for the other combo-C keywords. Marked so a reviewer can
disagree.
