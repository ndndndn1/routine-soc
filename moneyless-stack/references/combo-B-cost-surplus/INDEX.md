# combo-B — Marginal-cost reduction → non-essential-want absorption

## 0. Run metadata

- **run_date**: 2026-12-31
- **search_window**: 2024-12-31 → 2026-12-31 (last 2 years, strict)
- **prior_run**: none (first run for combo-B)
- **routine**: Research Routine v6
- **primary tool attempted**: HF `hf_fs search hf://papers` (per-keyword)
- **primary tool per routine spec**: Scopus / ScienceDirect, SSRN, Google Scholar — **not available** in this execution environment
- **fallback used**: web search (sociology-heavy keywords, non-arXiv venues)

## 1. Executive summary

Combo-B is a sociology-leaning combo whose keywords (right to repair,
design for repair/disassembly, circular economy, OSHW, fab lab, time use
survey, non-market work, post-growth, time banking) are almost entirely
indexed outside the sources this session can search — the primary
venues the routine itself names (Scopus, SSRN, Google Scholar) are
unavailable, and the HF paper index is CS/ML-dominated. Pooling the ten
per-keyword queries returned ~80 candidates after in-window filtering;
the closest fit was arXiv:2610.08737 (PhoneBot — OSHW humanoid reusing
smartphones) at **score 2.0** (open-source-hardware 1.0 + circular-economy
partial 0.5 + design-for-disassembly partial 0.5), failing the ≥ 2.5
threshold. Web search surfaced several directly on-target journal papers
(Keirsbilck & Dalhammar 2026 on the EU Right-to-Repair Directive;
Roskladka et al. 2025 on Design-for-Repair systematization) but none are
on arXiv and none were retrievable with abstracts here. Per routine, no
keyword expansion is allowed and sparse adoption must be recorded as
**근거 부족 (insufficient evidence)** — not re-litigated with proxy
corpora. The honest read: combo-B's sociology substrate cannot be mined
from this session's available tools and should be re-run from a Scopus /
SSRN-enabled session, or hand-sourced.

## 2. Adopted papers (≥ 2 keywords **and** total ≥ 2.5)

_None._

**근거 부족**. HF corpus is CS/ML-heavy; the sociology-core keywords of
combo-B (right-to-repair policy, non-market work, post-growth economics,
time banking) are not academic topics indexed on arXiv/HF at the depth
needed to populate this combo. Primary venues (Scopus/SSRN/Scholar) are
unavailable in this execution environment.

## 3. Rejected candidates (for traceability, not adoption)

Documented so a later run with proper tools can pick up:

| arXiv ID | title (abbrev.) | score | note |
|---|---|---|---|
| 2610.08737 | PhoneBot: Low-Cost Open Humanoid Reusing Smartphones | 2.0 | OSHW 1.0 + circular-economy partial 0.5 + design-for-disassembly partial 0.5 via "modular lower-body". Closest miss. |
| 2511.05798 | Open-Source Reproducible Tensegrity Robot | 1.0 | OSHW 1.0 only. |
| 2407.14847 | Integrated BIM+ML for Construction Demolition Circularity | 0.5 | circular-economy partial only. |
| 2401.06528 | PCB-Vision: RGB-Hyperspectral PCB Benchmark (E-waste) | 0.5 | circular-economy partial only. |
| 2501.16548 | Jevons' Paradox in AI (Luccioni, Strubell, Crawford) | 0.5 | post-growth partial via rebound-effect framing; not primary focus. |
| 2409.13674 | Topological Components in Community Currency Network | 0.5 | time-banking partial via community-currency framing (Sarafu, Kenya). |
| 2610.04018 | Labour reallocation in the green transition | 0 | adjacent sociology but no keyword match. |
| 2405.10452 | Public Attention in the Circular Economy via Topic Modelling | 0.5 | circular-economy partial only. |

## 4. Off-arXiv candidates to re-check with proper tools

Surfaced via web search; **not adopted** (no accessible abstract here,
not on arXiv):

- **Keirsbilck & Dalhammar (2026)**, _European Review of Contract Law_,
  22(1): on EU Right to Repair Directive, its measures, and their
  likely limited promotion-of-repair effect.
- **Roskladka et al. (2025)**, Springer: systematic review of
  Design-for-Repair (DfR) practices, framework for policymakers.
- **Chalmers preprint (2026)**: logistics impact of repairability
  legislation; nascent research on operational consequences.
- **Carl Dalhammar group (Lund IIIEE)**: expanded producer
  responsibility and design-for-repair incentives.

A later combo-B run with Scopus / SSRN / Google-Scholar access should
pick these up first.

## 5. Hypothesis score (1–5)

| sub-hypothesis | score | note |
|---|---|---|
| (a) Production infra physically reliable enough | — | out of scope for combo-B |
| (b) Surplus resources can absorb non-essential wants | 1 | insufficient evidence from accessible corpus; cannot score upward or downward from what was found |
| (c) Consensus from measurement | — | out of scope for combo-B |

## 6. Follow-up keywords + adjacent fields

**Five follow-up keywords (for next combo-B re-run, if tools improve):**
- repairability index (EU directive)
- modular hardware ecosystem
- commons-based peer production
- stewardship economics
- substitute-for-wages time currency

**Two under-explored adjacent fields:**
- Industrial ecology sub-discipline of "sufficiency research"
  (post-growth adjacent, often in _Journal of Industrial Ecology_)
- Repair café / community repair empirical studies (pre-2024 but a
  growing subfield)

## 7. Search log

Per-keyword `hf_fs search hf://papers` calls, 10–15 results each:

| keyword | HF results | in-window (≥2024-12) |
|---|---|---|
| right to repair | 10 | 3 (all off-topic — LLM "right to explain") |
| design for repair | 15 | 2 (off-topic — code repair, website design) |
| design for disassembly | 15 | 2 (disassembly = binary decomp, robotic prying) |
| circular economy product design | 15 | 4 |
| open source hardware | 15 | 5 |
| fab lab maker space | 3 | 3 (lab automation only) |
| time use survey | 15 | 2 (temporal information retrieval) |
| non-market work household | 1 | 1 (LLM household econ benchmark) |
| post-growth economics degrowth | 11 | 4 |
| time banking community exchange | 2 | 1 (Sarafu community-currency network) |

- **pooled after in-window**: ~27
- **dedup (arXiv ID)**: ~22 unique
- **≥ 2 keyword matches**: 2 (PhoneBot, PCB-Vision)
- **adopted at ≥ 2.5**: **0**

**Search confidence**: **low**. This combo's primary tools
(Scopus/SSRN/Scholar) are unavailable in this environment, and HF
coverage of the sociology keywords is thin-to-absent. The result is not
that no evidence exists — it is that the evidence lives in venues this
session cannot read.
