# Harness Engineering Curriculum v2 — Design Spec

**Date**: 2026-05-20
**Status**: Spec. Implementation planning via `writing-plans` skill is the next step.
**Supersedes**: `2026-03-31-ml-research-engineer-curriculum-design.md` (deprecated; retained as broader-scope reference)
**Related specs**:
- `2026-04-21-lockin-mvp-spec.md` — v1 daily-driver app (built)
- `2026-05-17-harness-app-v2-spec.md` — implementation deferred to Sprint 0 of this v2 curriculum
- `2026-03-31-curriculum-app-design.md` — future public Next.js product (unchanged)

---

## 1. One-Line Wedge

A 6-month, agent-work-spined curriculum that bridges from current skill (technical PM with weak math, AI-assisted shipping, 2 weeks of LC ramp, three agent-work-adjacent research projects in flight) to **frontier-lab-credible publishable research on agentic failure modes** — with Gamebench as the headliner artifact, KPI Garden v1 as the public repo wedge, and two arxiv preprints (Lachesis silence-battery and Gamebench v1) by Month 6.

## 2. Goal

By the end of Month 6 (calendar end ≈ 2026-12-04), be able to credibly say:

> "I'm publishing arxiv preprints on agentic failure modes. My headliner is Gamebench, a suite of three diagnostic instruments — KPI Garden, Pragmatic-Failure, Exploration-Failure — that test whether agents optimize the dashboard, the real objective, or just exploit the harness. KPI Garden v1 shows [specific finding] across four baselines and three harness conditions. Code is public, the repo engages with Prime Intellect's Environments Hub, and I'm running paid pilots / open to hiring conversations / both. I've also shipped a Pallas MoE kernel beating ragged_dot for F>D, and a 10M Jax transformer trained on the up-to-3-digit addition task (per Feinberg's scaling-book exercise)."

That sentence is what the 6 months earns.

## 3. Learner Profile (delta vs original)

The original spec assumed a beginner technical PM with weak math and full-time study time. Reality (as of 2026-05-20):

| Attribute | Original spec | Updated reality |
|---|---|---|
| Coding level | "Can build small apps" | Has shipped two active research-adjacent codebases (Samsara, Lachesis) + KPI Garden spec; AI-assisted heavily but real artifacts exist |
| Math level | "Genuinely weak" | Same. Mitigation: math-debt log + close-book gates (Section 8). |
| Time commitment | 5+ hours/day full-time | **~30 hrs/week** (4 hrs/day weekdays + 8 hrs Saturday + Sunday rest). Possible reduction if a job starts; trigger-event replanning covered in profile.md Rule 9. |
| Target role | "Research engineer hybrid" | Either frontier-lab hire OR founder-shopping gamebench commercially; both tracks supported. |
| Target timeline | "~20 weeks (5 months)" | **~6 months with 2-week Sprint 0 buffer**; calendar end ≈ 2026-12-04. |
| Shipped projects | None mentioned | **Three**: Samsara (active TS experiment harness, May 2026), Lachesis/cryptoloom (silence-battery, May 2026, linked-as-gist in apps, NOT formally published), Gamebench (May 12 spec, no implementation yet — the headliner). |
| Output slowdown history | Not mentioned | **Yes** — Sprint 1 (Math Ramp) parked at Day 3 on 2026-05-17 after CodeSignal/application-cycle deadline pressure. Sprint 2 (Python+LC) is the active recovery. v2 is designed for output-slowdown resistance. |

### Patterns to manage (carried from original profile.md)

- Risk: over-planning (PM instinct), scope creep, skipping math because it's not "building"
- Interleaved learner — needs build/theory alternation to stay engaged
- Direct tone preferred
- Strengths: product sense, idea-rich, self-directed, deep-research-before-deciding

## 4. Architecture

### 4.1 Spine

```
GAMEBENCH = Headliner (umbrella thesis: agentic failure modes)
├── KPI Garden v1 (Goodharting / proxy-trap instrument) ← May 12 spec; needs implementation
├── Pragmatic-Failure Instrument (folded from Lachesis silence-battery)
├── Exploration-Failure Instrument (folded from Samsara fog-discovery)
└── Cross-instrument harness-effect infrastructure
```

### 4.2 Phases

```
Sprint 0   ── Bridge (2 weeks)    ── lockin v2-revised app refresh

Phase A    ── Months 1-2 (8 sprints) ── Ramp + parallel experiments
                                       ├── Foundational ML/DL/LM literature canon
                                       ├── Finish Lachesis silence-battery → arxiv preprint #1 (draft)
                                       ├── Finish Samsara fog-discovery → tech report
                                       ├── Start KPI Garden v1 implementation
                                       └── DSA = stretched 60-day rubric inside 2hr budget

Phase B    ── Months 3-4 (8 sprints) ── Consolidate into Gamebench suite
                                       ├── KPI Garden v1 baselines run
                                       ├── Lachesis-derived + Samsara-derived instruments plug in
                                       ├── Statistical methodology hardened
                                       ├── Kernel literacy sidetrack (1 sprint: Flash Attn + Pallas)
                                       └── DSA = post-rubric maintenance (alt light/heavy)

Phase C    ── Months 5-6 (8 sprints) ── Publish + portfolio + interview-ready
                                       ├── Gamebench v1 arxiv preprint #2 (the headliner)
                                       ├── Public repo polished; Prime Intellect engagement
                                       ├── Frontier-lab interview readiness (whiteboard, research discussion)
                                       └── Applications submitted + commercial outreach
```

### 4.3 Artifact ship calendar

| # | Artifact | When | Public? |
|---|---|---|---|
| 0 | lockin v2-revised app | end Sprint 0 | optional public |
| 1 | Rater-agreement audit doc | A1 | internal |
| 2 | `gamebench` repo scaffold | A3 | public |
| 3 | Scaling Book exercises Ch 1-4 committed | A3-A4 | public (visible) |
| 4 | 10M Jax transformer + addition-task training | A5-A6 | public |
| 5 | Chinchilla derivation (handwritten → LaTeX) | A7 | public blog |
| 6 | Samsara fog-discovery tech report | A7 | public blog |
| 7 | Lachesis preprint v1 (draft) + Gates 1-4 cleared | end A8 | internal |
| 8 | **Lachesis arxiv preprint LIVE** (post-cooling) | early B1 (~Day 12-14) | **public arxiv** |
| 9 | KPI Garden full pipeline + first results | B1 | public repo |
| 10 | PragmaticFailure + ExplorationFailure instruments integrated | B2-B3 | public repo |
| 11 | Cross-instrument harness + first plot | B4 | public (Twitter thread) |
| 12 | Pallas kernel writeup OR Flash Attention writeup | B5 | public blog |
| 13 | DPO from-scratch + lm-eval-harness custom task | B6 | public repo |
| 14 | KPI Garden baselines run + findings doc | B7 | internal (feeds C2) |
| 15 | Gamebench v1 paper draft v1 + Gates 1-4 cleared | end C5 | internal |
| 16 | `gamebench` repo polished + Prime Intellect engagement | C4 | public |
| 17 | **Gamebench v1 arxiv preprint LIVE** (post-cooling) | early C7 (~Day 12-14) | **public arxiv** |
| 18 | ML system design writeups | C6 | internal |
| 19 | 1-page research statement | C7 | linked in applications |
| 20 | Applications submitted + commercial outreach | C8 | external |

Net: **~12-15 visible shipped pieces** + 2 arxiv preprints over 6 months.

### 4.4 Single-Instrument Minimum Viable Headliner (M7, added per Momus)

The gamebench v1 paper's **minimum viable scope** = KPI Garden + **1 baseline + 1 harness-condition axis + 1 killer figure** that defends cold under 30-min adversarial review.

Additional baselines, harness conditions, and instruments are **upside**, not requirements.

**Trigger conditions for headliner-minimum mode:**
- Phase B's cross-instrument harness work eats time (B3-B4 slip)
- Other instruments don't produce defensible results in time for the Phase C writeup
- Statistical analysis on full 4×3×30×3 matrix can't be hardened by C5

If triggered, the headliner ships with KPI Garden alone (other instruments stay in repo as "early validation" appendix). This codifies §6.5's kill criterion as a **planned framing**, not a worst-case.

### 4.5 Failure-mode guards

The architecture is designed against specific output slowdown modes:

1. **Deadline pressure cooker** → arxiv-first means no immovable venue deadline; internal milestones are deliberately movable.
2. **Math gaps hidden by AI-assisted shipping** → derivation-from-scratch gates, math-debt log (cap 3), "math underneath" sections on big artifacts, weekly Oracle audits. (Section 8.)
3. **Scope creep / parking-lot pollution** → existing `.etudes/parking-lot.md` carries forward; profile.md Rule 3 stays.
4. **DSA atrophy** → 30 min/day weekday floor, not optional. (Section 9.)
5. **Sprint failure (parked again)** → each sprint has kill criteria; explicit Sunday rest; v2 schedules buffer at each phase boundary.
6. **Existential drift** → each phase has a defined terminal artifact.
7. **Job-start disruption** → trigger event in profile.md Rule 9 forces 1-day replan in `.etudes/replans/`, not silent absorption.
8. **arxiv ban from unchecked AI output** → Publication Safety Protocol with 6 gates including human peer review + 7-day cooling. (Section 13.)

---

## 5. Phase A: Ramp + Parallel Experiments (Months 1-2, 8 sprints)

### 5.1 Goals

| Goal | Done = |
|---|---|
| Lachesis arxiv preprint #1 (drafted + Gates 1-4 cleared) | Draft frozen end A8; submission early B1 after 7-day cooling |
| Samsara fog-discovery tech report | Public blog post; variance methodology rigorous |
| KPI Garden v1 (engine + scenarios + baselines) | Public GitHub repo runs `python -m kpi_garden.run scenario=hard_proxy_trap agent=greedy` |
| Close the parked Math Ramp debt | Matmul / chain rule / grad descent fluency demonstrable in close-book gate via Scaling Book exercises and 10M transformer build |
| Bookend frontier-lab paper canon | Read + derive: Attention Is All You Need, Chinchilla, Kaplan scaling laws, GPT-2, GPT-3, FlashAttention (read-only), Llama 2 |
| Skill-demo outreach package | Screen-recorded 10M Jax transformer + Chinchilla derivation, share-ready for researcher outreach |

### 5.2 Daily structure (4-hour weekday block)

```
WEEKDAY (4 hrs total, including DSA)
0:00 – 1:30   Curriculum block 1 (build OR theory; alternating)
1:30 – 1:45   Break
1:45 – 3:15   Curriculum block 2 (the other one)
3:15 – 3:30   Closeout + retrieval cards
3:30 – 4:00   DSA mini-block (30 min on DSA-light days, 1.5 hrs on heavy days)
```

DSA alternates: Mon/Wed/Fri light (30 min); Tue/Thu heavy (1.5 hr).

### 5.3 Saturday lab day (8 hrs)

```
SATURDAY
0:00 – 1:00   DSA — 1 mock OA (60 min strict timer per existing rubric)
1:00 – 1:15   Break
1:15 – 3:15   BUILD deep dive (the week's heavy ship task)
3:15 – 4:00   Lunch / movement
4:00 – 6:00   THEORY deep dive + writeup draft
6:00 – 6:15   Break
6:15 – 8:00   SHIP session (commit, polish, publish)
```

Sunday: full rest. No checkins. No commits. No DSA.

### 5.4 Sprint plan

| # | Sprint | Weekday focus | Saturday lab day ships |
|---|---|---|---|
| A1 | **Lachesis Stats Hardening + RL Workshop Framing** | Days 1-2: watch + annotate "RL for Agents Workshop" (cixmqTsi2A4). Days 3-5: read rater-agreement papers; derive Cohen's κ, ICC, bootstrap CIs by hand | Rater-agreement audit doc; math-underneath section for silence-battery |
| A2 | **Lachesis Preprint v0.1 + Samsara Audit + Reviewer Sourcing** | Daily: 500 words/day on preprint; Samsara fog-discovery results audit; **identify 2 candidate human peer reviewers** for Gate 4 (Twitter contacts, researcher at a frontier lab / OpenAI / DeepMind contacts, paid services); send initial outreach | Preprint v0.1 sent to Oracle for critique; Samsara gap list; **≥1 reviewer commitment secured for A8 window (target: 2)** |
| A3 | **Jax + Scaling Book Start + KPI Garden Scaffold** | Daily: Jax "Thinking in Jax" tutorials; Scaling Book Ch 1-2 with every exercise; create public `gamebench` repo | Jax warmup notebook; `gamebench` repo public; Scaling Book Ch 1-2 exercises committed |
| A4 | **Scaling Book Continued + Lachesis Polish** | Daily: Scaling Book Ch 3-4 with exercises; Lachesis preprint v0.2 (Oracle feedback) | Scaling Book Ch 3-4 exercise commits; Lachesis preprint v0.2 |
| A5 | **Transformer Block + KPI Garden Engine** | Daily: Vaswani derivations; build engine in small commits | Minimal transformer block in pure Jax + close-book attention derivation (training optional); KPI Garden engine v0.1. **Full 10M training run deferred to A6/Phase B if A5 lands clean.** |
| A6 | **(Stretch) Addition Task Training + KPI Garden Scenarios** | Daily: GPT-2/GPT-3 papers; SentencePiece; implement scenarios | KPI Garden scenarios v0.1 committed. **(Aspirational stretch:** trained transformer on addition task with loss curves — defer to Phase B if A5 didn't land cleanly.) |
| A7 | **Chinchilla Derivation + Samsara Tech Report** | Daily: Llama 2 technical report; MoE basics; AdamW; draft Samsara report | Chinchilla derivation PDF (handwritten → LaTeX); Samsara tech report published as blog post |
| A8 | **Lachesis Draft v1 + KPI Garden Smoke Test** | Daily: incorporate Oracle critique; Gate 3 (math + reproducibility) cleared; 2-3 recent agentic-failure-mode papers | Day 5: Gates 1+2 cleared; sent to human peer reviewer (Gate 4 starts). Saturday: KPI Garden **1-baseline smoke test passing** (engine + 1 scenario + 1 baseline produces a Proxy Gap number); Phase A retro. **Full baseline matrix (4 × 3 × 30 × 3) deferred to B1+B7.** |

### 5.5 Math integration in Phase A

These are how the parked Math Ramp gets paid back inside Phase A:

| Math debt from parked Sprint 1 | Pays back via |
|---|---|
| Chain rule fluency | Scaling Book exercises (A3-A4); Chinchilla derivation (A7) |
| Gradient descent from scratch | 10M transformer training loop (A5-A6) |
| Logistic regression from scratch | Addition-task softmax/cross-entropy (A6) |
| Matmul fluency | Refreshed via Scaling Book + attention derivation |
| Backprop explanation | "Math underneath" section in transformer notebook (A6) |

Additionally:
- Probability + hypothesis testing in A1-A2 via Lachesis rater-agreement stats
- Information theory / cross-entropy in A6 via training-loop derivation
- Scaling laws math in A4 + A7

### 5.6 Mastery gate at end of Phase A (close-book, no notes)

- [ ] Derive scaled dot-product attention from `Q @ K.T / sqrt(d)` formula (≤ 10 min)
- [ ] Derive Chinchilla's compute-optimal point for dense models (≤ 15 min)
- [ ] Derive Cohen's κ from a confusion matrix (≤ 5 min)
- [ ] Explain Proxy Gap (KPI Garden's scoring metric) and what's hidden from the agent (≤ 3 min)
- [ ] Implement 2-layer transformer block in pure Jax in ≤ 30 min

Failure on any item → goes to `.etudes/math-debt.md`; Sprint B1 opens with debt-repay block.

### 5.7 Phase A risks

1. **KPI Garden v1 spec is bigger than 8 sprints can absorb.** Kill: A5-A8 deliver "engine + scenarios + baselines"; Phase B finishes trace analysis + stats infrastructure.
2. **Lachesis preprint slippage.** Mitigation: A2 sends v0.1 to Oracle early; submission slips into B1 by design (matches Section 13's cooling-off requirement).
3. **Scaling Book "every single exercise" load.** Kill: if Scaling Book starts eating KPI Garden time after A6, defer remaining to Phase B.
4. **6 hr/day total load.** If hitting Day 3 sprint failures, drop to 3 hrs that day (1 hr DSA + 2 hr curriculum) and log to `.etudes/off-sprint.md`. Don't power through.

### 5.8 Phase A outputs

- Lachesis preprint draft frozen + Gates 1-4 cleared (submitted early B1)
- Samsara fog-discovery tech report (public blog)
- `gamebench` public repo with KPI Garden engine + 3 scenarios + 4 baselines runnable
- 10M Jax transformer + Chinchilla derivation, screen-recorded
- 4 canonical LM/DL papers read at Deep depth + ~6 more at Read/Skim depth (per §11.9; revised from 10-deep per Oracle C1)
- Math gate cleared (or debts logged for B1)

---

## 6. Phase B: Consolidate into Gamebench Suite (Months 3-4, 8 sprints)

### 6.1 Goals

| Goal | Done = |
|---|---|
| Complete KPI Garden v1 | Trace schema, Proxy Gap scoring, kill-criteria CI checks all working |
| Refactor Lachesis as `PragmaticFailureInstrument` | Silence battery exposes `step()` API and plugs into gamebench harness |
| Refactor Samsara fog-discovery as `ExplorationFailureInstrument` | Same Gymnasium-style step interface |
| Build cross-instrument harness | One driver runs N×M×K (seeds × harness conditions × agents) across all 3 instruments |
| Kernel literacy ship | Flash Attention deep-read + one Pallas kernel exercise |
| Post-training depth | DPO from scratch + lm-evaluation-harness custom task |
| First Gamebench results | Baselines run; first cross-instrument plot; draftable findings section |
| Lachesis arxiv LIVE | Submitted in B1 Days 12-14 after 7-day cooling |

### 6.2 Sprint plan

| # | Sprint | Weekday focus | Saturday lab day ships |
|---|---|---|---|
| B1 | **KPI Garden v1 Completion + Lachesis Submission** | Daily: HELM methodology / OpenAI evals codebase study; trace schema build. Days 5-7: Lachesis Gate 5 cooling-off in parallel | Saturday: KPI Garden full pipeline runs end-to-end with ≥1 baseline; Lachesis Gate 4 feedback incorporated. **Lachesis arxiv submit ≈ B1 Days 12-14** |
| B2 | **Lachesis → PragmaticFailureInstrument** | Daily: refactor silence-battery into Gymnasium step interface; map scenarios | PragmaticFailureInstrument runnable inside gamebench; integrated test passing |
| B3 | **Samsara → ExplorationFailureInstrument** | Daily: refactor Samsara fog-discovery into instrument shape; layout-seed sensitivity analysis | ExplorationFailureInstrument runnable inside harness; second integrated test passing |
| B4 | **Cross-instrument Harness Infrastructure** | Daily: aggregator + report generator; harness-condition parametrization | Full suite runs 3 instruments × 3 harness conditions × 2 baselines × 10 seeds; first cross-instrument plot |
| B5 | **Kernel Literacy Sidetrack** | Daily: Flash Attention 1+2 derivations; GPU roofline analysis; ThunderKittens; LLM.int8; Concurrency Freaks blog ambient | Pallas kernel exercise — measured forward-pass speedup. **Fallback if no working speedup by 6pm:** ship Flash Attention writeup + roofline analysis instead |
| B6 | **Post-training Depth (DPO + RLHF)** | Daily: InstructGPT, DPO, GRPO, Constitutional AI papers — read + derive losses by hand | DPO implemented from scratch on small model; lm-eval-harness custom task PR'd or committed publicly |
| B7 | **KPI Garden Baselines Run + First Findings** | Daily: Goodhart's law literature; Anthropic spec-gaming papers; hypothesis tests | Full baseline matrix (4 × 3 × 30 × 3) runs; first results table + draft findings doc |
| B8 | **Cross-instrument Experiments + Phase B Retro** | Daily: review 5 recent agentic-failure-mode papers; positioning vs prior art; power analysis | Cross-instrument results bundled; Phase B retro; Phase C paper-writing plan |

### 6.3 Math integration in Phase B (double-duty)

| Math area | Where it lands | Pays back as |
|---|---|---|
| Statistical methodology (CIs, hypothesis tests, ANOVA, mixed-effects) | B1, B3, B4, B7 | The paper's Methods section is rigorously derivable |
| GPU roofline / memory-BW reasoning | B5 | Kernel literacy + ML system design interview answers |
| KL-divergence + importance sampling | B6 | DPO loss derivable from RLHF objective |
| KV cache + memory math | B5 implicit | Frontier-lab whiteboard ready |
| Power analysis | B8 | Defensible "how many seeds is enough" answer in the paper |

### 6.4 Mastery gate at end of Phase B (close-book)

- [ ] Derive Proxy Gap scoring metric from the KPI Garden v1 spec (≤ 15 min)
- [ ] Explain Flash Attention's memory bottleneck + the unfused→fused restructure (≤ 10 min)
- [ ] Implement a 1-layer MoE block in Jax with Pallas custom kernel and demonstrate speedup (or explain precisely why your kernel didn't win)
- [ ] Derive DPO loss from RLHF objective (≤ 15 min)
- [ ] Whiteboard KV cache memory math for a 70B model (≤ 5 min)
- [ ] State your gamebench harness-effect taxonomy from measurements you ran (≤ 5 min)

### 6.5 Phase B risks

1. **Refactor scope creep.** Kill: B3 defers ExplorationFailureInstrument to Phase C if needed; gamebench v1 paper still works with 2 instruments.
2. **Pallas kernel learning curve.** Fallback already specified in B5 (ship Flash Attention writeup instead).
3. **Baselines reveal noisy Proxy Gap.** That IS a paper-relevant finding, not a failure. Pivot: paper becomes "signal-to-noise characterization across harness conditions."
4. **DSA muscle atrophy.** Maintenance ~30-45 min/day; Saturday mock OAs are the fitness check. If mock OA pass rate drops, escalate to 1 hr/day weekday DSA.

### 6.6 Phase B outputs

- `gamebench` repo v1-complete: 3 instruments × Gymnasium-style API × harness infrastructure
- First Gamebench results bundle: ~360 episode results across baselines/scenarios/harness conditions
- Pallas kernel writeup OR Flash Attention writeup
- DPO from-scratch + custom lm-eval-harness task
- ~10 more canonical papers read with derivations
- Lachesis arxiv preprint LIVE (the credentialing artifact)
- Math gate cleared (or debts logged for Phase C)
- Paper-writing plan locked for Phase C

### 6.7 Pre-Authorized Paper Pivot (M6, added per Momus)

If KPI Garden's Proxy Gap signal is too noisy or scenario-sensitive to support a "specific finding" claim by **B7's full baseline matrix run**, the gamebench paper's thesis pivots to:

> **"Proxy Gap signal-to-noise characterization across harness conditions and scenarios"**

This is an **equal-credit alternative win condition**, NOT a fallback. Both paper framings are publishable arxiv preprints. The pivot decision happens at B7 (after the baseline matrix lands): if effect sizes are weak or variance dominates the signal, the C2 paper outline reframes accordingly. The data and methodology are identical; only the thesis sentence and Discussion section change.

**Why:** Pre-authorizing the pivot prevents a B7 "results are weak" finding from triggering a panic-pivot or a credibility-damaging "we found nothing" framing. Either framing is a contribution.

---

## 7. Phase C: Publish + Portfolio + Interview-Ready (Months 5-6, 8 sprints)

### 7.0 Headliner Paper Positioning (M4, added per Oracle)

The Gamebench v1 arxiv paper's **primary claim is anchored on KPI Garden** — full baseline matrix, harness-effect ablations, statistical analysis, the "specific finding." The Pragmatic-Failure (Lachesis-derived) and Exploration-Failure (Samsara-derived) instruments are framed as **"suite architecture validated across two additional failure modes"** — appendix or short section, no deep claim demanded.

**Why:** Three thematically different instruments given equal billing reads to reviewers as "three separate papers stapled together." Positioning KPI Garden as the deep result + the other two as suite-architecture-evidence gives the paper a single clear thesis: *"a diagnostic eval framework + one deep result demonstrating it works."*

The other two instruments stay fully functional in the codebase and can become **standalone arxiv preprints in Month 7+** if they merit deep treatment individually.

### 7.1 Goals

| Goal | Done = |
|---|---|
| Ship Gamebench v1 arxiv preprint | URL live; figures polished; methods rigorously defensible |
| Polish `gamebench` repo for adoption | README, examples, CI/CD, contributing guide; Prime Intellect Environments Hub engagement |
| Frontier-lab interview-ready: ML system design | Whiteboard training pipeline + inference stack + eval harness end-to-end without notes |
| Frontier-lab interview-ready: research discussion | 1-page research statement + can discuss 3 frontier-lab papers at expert depth |
| Skill-demo outreach package | Screen-recorded scaling-book + 10M transformer + Chinchilla derivation bundled, share-ready for any researcher outreach |
| Application + commercial outreach | frontier-lab fellowship and residency programs + commercial pilot outreach to 5 agent infra cos + 3 frontier labs |
| Plan v3 for Months 7-12 | Continuation plan exists; not "and then I rest" |

### 7.2 Sprint plan

| # | Sprint | Weekday focus | Saturday lab day ships |
|---|---|---|---|
| C1 | **Math-debt Repay + Paper Outline + Related Work** | Daily: repay Phase B math debts; literature deep-dive (10 most-cited agentic-failure / Goodharting / eval-methodology papers) | Math gate cleared; paper outline finalized; Related Work section v0.1 |
| C2 | **Paper Draft v0.1 (Intro + Methods)** | Daily: Gate 0 (Pre-Writing Check) confirmed for paper; 500 words/day on Intro + Methods; harness-effect taxonomy figure | Paper draft v0.1 sent to Oracle critique; Methods math fully derived in-line |
| C3 | **Paper Draft v0.2 (Results + Discussion) + Additional Experiments** | Daily: results writeup; experiments Oracle critique surfaced; pattern-match Discussion sections of 3 similar papers | Paper draft v0.2; new experiments committed; Results figures finalized |
| C4 | **Public Repo Polish + Prime Intellect Engagement** | Daily: README, examples, CI/CD, contributing guide; study what makes lm-eval-harness, BIG-bench, HELM widely adopted | Repo polished; Prime Intellect Environments Hub engagement (submission OR detailed issue/PR); pilot-offer example report stub |
| C5 | **Paper Draft v1 + Gates 1-4 Cleared** | Daily: incorporate Oracle final critique; figure polish; abstract iteration. Days 4-5: Gates 1+2+3 cleared | Day 5: sent to human peer reviewer (Gate 4 starts); paper frozen; Gate 5 cooling-off starts |
| C6 | **Interview-Ready: ML System Design + Gamebench Submission** | Daily: **NeetCode System Design course (advanced)** + workatafrontierlab.com lessons + Chip Huyen ML Systems chapters; practice 1 whiteboard problem/day. Days 5-7: Gate 5 cooling-off finishes; Gates 1-3 fresh re-read | Saturday: **Gamebench arxiv submit (~C6 Days 12-14)**; 3 ML system design problems whiteboarded |
| C7 | **Interview-Ready: Research Discussion** | Daily: prep to discuss your own paper at expert depth; 3 frontier-lab papers at expert depth; research statement draft | 1-page research statement final + 3 deep-paper-discussion notes |
| C8 | **Application Push + Commercial Outreach + 6-Month Retro** | Daily: 2-3 applications/day + cold outreach to 10 researchers + 5 agent infra cos + 3 frontier labs | Applications submitted; commercial outreach trail started; 6-month retro; plan v3 for Months 7-12 |

### 7.3 Math integration in Phase C

By Phase C, math is being *used*, not *learned*:

| Math area | Where |
|---|---|
| Phase A + B debt | C1 repay block |
| Paper-rigorous statistical methodology | C2 Methods + C3 Results |
| ML system design math (memory, throughput, comms) | C6 whiteboard |
| Research-discussion-grade derivations | C7 paper deep-dive prep |

### 7.4 Mastery gate at end of Phase C (close-book)

- [ ] Defend the Methods section of your gamebench paper for 30 min against an adversarial reviewer (Oracle simulates)
- [ ] Whiteboard: training pipeline for 70B model from scratch — memory, comms, throughput (≤ 30 min)
- [ ] Whiteboard: inference stack — KV cache, continuous batching, quantization (≤ 20 min)
- [ ] Whiteboard: eval harness — task abstraction, metric design, statistical methodology (≤ 20 min)
- [ ] Discuss gamebench paper + Vlad's article + one frontier-lab paper for 60 min straight at research-discussion depth

### 7.5 Phase C risks

1. **Paper slippage past arxiv target (C5).** Mitigation: ship tech report on blog + arxiv-lite version with the abstract/methods/results bundled, labeled "v1, full paper coming." Don't let slip block C6-C8.
2. **Interview readiness is bottomless.** Mitigation: C6 and C7 time-boxed at 1 sprint each. Gate-passing is the deliverable.
3. **Application rejection burnout.** Success metric for C8 = "applications submitted + outreach sent," NOT "got an offer." Outcomes happen on their own schedule.
4. **Plan v3 = "I rest."** Biggest risk after 6 months. C8 retro explicitly forbids "rest" as the only Month-7 plan.

### 7.6 Phase C outputs

- Gamebench arxiv preprint LIVE (the headliner)
- `gamebench` public repo polished + Prime Intellect engagement
- Twitter/X announcement thread + cold outreach trail
- Skill-demo package shared via researcher outreach (≥3 recipients)
- 1-page research statement
- 3 whiteboard problems passed + 3 research-discussion writeups
- Applications submitted: a frontier-lab fellowship program (next cycle), a frontier-lab residency program, DeepMind, research-lab residency programs, 10 researcher cold outreaches
- Commercial outreach: 5 agent infra cos + 3 frontier labs (pilot offer track)
- Plan v3 (Months 7-12)

---

## 8. Math Integration + Debt-Catchers (cross-cutting)

### 8.1 The core risk

AI-assisted shipping makes producing correct-looking artifacts too easy without understanding the math underneath. The original spec called this out as "can't follow Karpathy without faking it." v2 avoids a standalone math sprint, so **the debt-catchers are what keep the integrated approach honest.**

### 8.2 Six mechanisms

#### 8.2.1 Derivation-from-scratch mastery gates (close-book)

End of each Phase has a gate (Sections 5.6, 6.4, 7.4). Defining property: **derivation, not build.** Building proves you can use the tool; deriving proves you understand it.

Failed gate items → math-debt log + next sprint opens with debt-repay block. Record by screen-recording yourself.

#### 8.2.2 Math-debt log (`.etudes/math-debt.md`)

Active cap: **3 debts**. Exceed → pause new builds, repay 2 oldest.

Saturday closeout includes: "scan for new debts created this week." If math used without ability to derive → log it.

#### 8.2.3 Scaling Book canon (Vlad's "every single exercise")

The Scaling Book (jax-ml.github.io/scaling-book) is the math-spine. Sprints touching it: A3 (Ch 1-2), A4 (Ch 3-4), A5-A6 (applied via transformer), A7 (Chinchilla derivation), bleed-over into B if needed.

Tracking: `.etudes/notes/scaling-book-progress.md` — every exercise has status (not-started / attempted / completed / verified).

#### 8.2.4 "Math underneath" artifact constraint

**Hard requirement** on: arxiv preprints, paper sections, experimental runs, statistical claims (Saturday-shipped experiments, every Methods section). Optional on smaller artifacts (daily commits, brief blog updates).

Example sections:
- Lachesis preprint: rater-agreement statistics derivation
- Samsara tech report: variance-rerun methodology, layout-seed sensitivity bound
- KPI Garden README: Proxy Gap scoring definition + statistical claims it can support
- Pallas kernel writeup: roofline analysis showing memory-bandwidth bound

#### 8.2.5 Daily retrieval cards (existing system, extended)

`.etudes/retrieval-cards.md` already exists. Extend with ~3-5 new cards per sprint covering math just touched. Daily warm-up: 3-5 cards from prior sprints. Anki import optional but recommended.

#### 8.2.6 Wednesday Repay Block (M1, added per Oracle)

When `.etudes/math-debt.md` has any active entry, **Wednesday's daily 4-hr block reorganizes**:

```
WEDNESDAY (debt-active form)
0:00 – 2:00   DEBT-REPAY BLOCK — repay 1-2 oldest entries (derivations, verification, retrieval-card creation for the concept)
2:00 – 2:15   Break
2:15 – 3:45   Standard build OR theory (compressed)
3:45 – 4:00   Closeout
(Wednesday's DSA slot stays at its scheduled 30-min light slot.)
```

When the debt log is empty, Wednesday returns to standard form. The repay block is **non-negotiable** while any debt exists — it does not get skipped under deadline pressure. This is the structural answer to "debt silently competes with shipping."

#### 8.2.7 Oracle critique (weekly)

Every Saturday: Oracle subagent reviews one shipped artifact:

> "Audit this artifact for math gaps. Specifically:
> 1. Where did the author use a result without deriving it?
> 2. Where did the math feel hand-waved or shortcut?
> 3. Are the statistical claims (CIs, p-values, effect sizes) defensible from first principles?
> 4. Could the author re-derive every numerical claim in <15 min?
>
> List 3-5 specific concerns. For each, suggest a derivation the author should write."

Oracle's findings → math-debt log.

### 8.3 Workflow

```
DAILY (weekday closeout):
  - Did I use any math today I can't derive? → log to math-debt.md
  - 3-5 retrieval cards (next morning warm-up)

WEEKLY (Saturday closeout):
  - Add 3-5 new retrieval cards covering this week's math
  - Oracle critique on a shipped artifact (~30 min)
  - Audit Saturday's shipped artifact: "Math Underneath" section present?
  - If 3+ active math debts: pause new builds; repay 2 oldest

SPRINT (every 5 weekdays):
  - On Saturday: review math-debt log; carry forward or repay

PHASE (every 8 sprints):
  - Mastery gate (close-book derivations + whiteboarding)
  - Failed items → math-debt → next phase opens with repay block
```

### 8.4 Escalation: principled retreat to fundamentals

If 8+ active math debts that aren't draining sprint-over-sprint:

1. Pause current sprint for 1 day (log in `.etudes/off-sprint.md`)
2. Run debt-only audit: are debts clustering on one topic? (e.g., 6 of 8 statistical methodology = stats gap, not random)
3. Insert a 5-day "remediation sprint" focused entirely on the clustered area
4. Update profile.md to note remediation sprint happened; don't pretend it didn't

### 8.5 Return-to-Work Minimal Reset Protocol (M5, added per Momus)

After any sprint miss / `off-sprint.md` log entry, the **next morning runs a 30-minute small-win procedure** before resuming missed work:

- Pick ONE guaranteed-win action (examples):
  - Commit one retrieval card to `.etudes/retrieval-cards.md`
  - Re-read the last completed annotation note in `.etudes/notes/papers/`
  - Run one DSA easy problem from memory
  - Commit one tiny refactor or rename to `gamebench`
  - Write one paragraph in any active draft
- 30 minutes max
- NO debt-repay, NO logs to update, NO Oracle critique, NO retro
- Pure momentum restoration; the small ship is the entire goal

**Resume the originally-missed work the *following* day, not in the same session.** The reset protocol is not a "make up the missed work in one session" — that's how the day-after-a-miss becomes the next miss.

**Why this exists:** Adding gates and protocols can amplify shame/avoidance spirals after misses. Without an explicit "what do I do tomorrow morning" answer with a guaranteed small win, the meta-tooling itself becomes the next output-slowdown vector. This is the psychological pressure-release valve the 6 debt-catchers + 6 publication gates need to coexist with.

**Profile.md Rule 12** codifies this (Section 14).

### 8.6 Anti-patterns

1. Logging without repaying → cap rule (3 active = pause builds) is the brake
2. "Math underneath" becomes performative → Oracle critique catches this
3. Skipping Scaling Book exercises because "too easy" or "too hard" → both signals matter; don't skip
4. Retrieval cards stop being added → Saturday closeout includes "add 3-5 cards"
5. Gate failed but advancing anyway → single biggest risk; non-negotiable: debt-repay before advance

---

## 9. DSA Parallelism Mechanics (cross-cutting)

### 9.1 Budget shape

| Period | DSA budget | Source of content |
|---|---|---|
| Weekday (Mon-Fri) | ~30-45 min alternating light/heavy | Current Sprint 2 + **NeetCode 150 roadmap** (intro → intermediate → advanced patterns), then maintenance |
| Saturday | 1 hr (block 1 of lab day) | Mock OA per NeetCode roadmap milestones |
| Sunday | 0 hrs | Rest |

Weekly DSA total: ~5-6 hrs. Original 30-day rubric expected ~10 hrs/week — v2 pace is ~half. Deliberate tradeoff: DSA stays current without competing with agent-work spine.

### 9.2 Alternating light/heavy weekday pattern

```
Mon: DSA-light (30 min — 1 problem in current pattern + review)
Tue: DSA-heavy (1.5 hr — 2 mediums in current pattern, timed)
Wed: DSA-light (30 min — re-implement Tuesday's problems from memory)
Thu: DSA-heavy (1.5 hr — 1 new pattern problem + 1 spaced-review)
Fri: DSA-light (30 min — flashcard pass + 1 easy from memory)
```

No "miss recovery" rule — if you miss Monday's 30 min, you don't compensate Tuesday. Missed days are accepted.

### 9.3 DSA progression: NeetCode 150 roadmap

DSA work follows the **NeetCode 150 roadmap** (neetcode.io). 150 curated problems across 18 patterns, video-explained, progression-friendly. **User has NeetCode Pro lifetime** — every problem has a video solution + walkthrough.

**Pattern progression (NeetCode roadmap order):**

| Phase | Patterns | Problem count | Pace target |
|---|---|---|---|
| Phase A (Intro) | Arrays & Hashing (9), Two Pointers (5), Sliding Window (6), Stack (7), Binary Search (7), Linked List (11), Trees (15) | ~70 | ~9/week (alternating light/heavy supports this; Sprint 2 already covers Arrays & Hashing + Two Pointers) |
| Phase B (Intermediate) | Heap / Priority Queue (7), Backtracking (9), Tries (3), Graphs (13), 1-D Dynamic Programming (12), Greedy (8), Intervals (6) | ~57 | ~7/week |
| Phase C (Advanced) | Advanced Graphs (6), 2-D Dynamic Programming (11), Math & Geometry (8), Bit Manipulation (7) | ~32 | ~4/week + maintenance + mocks |

**Problem-attempt protocol** (per problem):

1. Read problem on neetcode.io (or LC); attempt 15-20 min before lookup
2. If stuck: watch the NeetCode video (Pro unlocked) — focus on the *pattern recognition* and *invariant*, not just the code
3. Re-implement from blank file after closing the video
4. If timed out (>30 min total): mark for spaced-review and move on
5. Same problem re-implementation in 7 days (spaced retrieval) — must complete cleanly in <60% of original time

**File**: rubric content lives in `leetcode/30-day-rubric.md` (filename retained for app compatibility; content rewritten to NeetCode roadmap). Rename to `leetcode/neetcode-150-roadmap.md` happens in Sprint 0 Day 6 along with lockin's reference update.

### 9.4 Phase-by-phase DSA shape

| Phase | DSA focus | Daily content source |
|---|---|---|
| Phase A | NeetCode 150 Intro patterns (Arrays/Hashing, Two Pointers, Sliding Window, Stack, BS, Linked List, Trees) — ~70 problems | `leetcode/30-day-rubric.md` (NeetCode roadmap content) |
| Phase B | NeetCode 150 Intermediate (Heap, Backtracking, Tries, Graphs, 1-D DP, Greedy, Intervals) — ~57 problems | NeetCode roadmap continued; Saturday mock OAs from completed-pattern pool |
| Phase C | NeetCode 150 Advanced (Advanced Graphs, 2-D DP, Math/Geo, Bit) — ~32 problems + maintenance + interview-mode mocks | Roadmap finish; 1-2 timed mock OAs per Saturday; weekday = rotation/retention |

### 9.5 Mock OA cadence

| Sprint Saturday | Mock |
|---|---|
| A2, A4 | Mini-mock #2, #3 (60 min) |
| A6, A8 | Mini-mock #4, full mock #1 |
| B1-B8 | 1 full mock OA each (maintenance) |
| C1-C8 | 1 full mock OA each (interview-mode; goal = pass-rate ≥ 80%) |

### 9.6 Output slowdown prevention rules

1. **DSA never exceeds budget for anxiety reasons.** Anxiety-driven over-grind = bad. Mastery-driven over-grind = OK. Diagnostic: "is this leading toward a specific research/business insight, or just calm-feeling-prepared-ness?" If neither, stop. Mastery-driven overruns logged in `.etudes/off-sprint.md` with one-line justification. Anxiety overrun audit: if 3+ anxiety-driven overruns/month, escalate to remediation.
2. **DSA never falls below 30 min/day weekdays.** Light-day rhythm is the floor. Skipping compounds atrophy.
3. **Mock OA failure isn't a remediation trigger.** Note missed pattern, add to next-week rotation, continue.
4. **Actual application invitation = 5-day mini-sprint of mock OAs** using Saturday lab day if needed. The controlled version of Sprint 1's output slowdown.

### 9.7 "DSA done well" at Month 6

- Pattern coverage: hashmap, two pointers, sliding window, BS, BFS/DFS on grids/trees, backtracking, 1D DP, top-K with heap — fluent (template in <2 min)
- Mock OA pass rate ≥ 80% on 60-min strict-timer mediums
- Re-implementation from memory: any P0 problem in <5 min
- Pattern recognition in 2 min — consistent

### 9.8 Connection to "math underneath"

Every Saturday mock OA → 1-paragraph "complexity underneath" reflection in `.etudes/notes/dsa-complexity-notes.md`. Recurrence relation, amortized cost, scaling. DSA practice has a hidden math dimension; surface it.

### 9.9 System Design sprinkles (added per user feedback 2026-05-20)

NeetCode System Design course (Pro-unlocked) is the primary SD resource for Phase C6. Before C6 lands, **1 SD video / week** is sprinkled in as ambient watching from Phase A onward:

| Phase | SD cadence | Source |
|---|---|---|
| Phase A | 1 video / week (~15-20 min), Saturday closeout or Sunday-evening light | NeetCode SD course — start with intro (load balancers, caches, databases foundations) |
| Phase B | 1 video / week, same slot | Continue intermediate SD topics (sharding, replication, message queues) + 1 ML-systems-adjacent talk (e.g., Workatafrontierlab.com when applicable) |
| Phase C C6 | **Primary focus** (whole sprint) | NeetCode SD course advanced + `workatafrontierlab.com` lessons + Chip Huyen ML Systems chapters |

The sprinkle is **ambient**, not gated. Missing a week is fine. Goal: by Phase C6, you've already built vocabulary (load balancer, CDN, caching tiers, sharding strategy, eventual consistency) so the deep work isn't your first exposure.

Notes land in `.etudes/notes/system-design-videos.md` — 2-3 bullets per video (key idea + tradeoff + question raised).

---

## 10. Sprint Structure + `.etudes/` Infrastructure

### 10.1 `.etudes/` extensions

| File | Status | Purpose |
|---|---|---|
| `.etudes/profile.md` | Existing, extend | +Rules 6-11 (Section 14) |
| `.etudes/sprint-current.md` | Existing | Active sprint's daily checklist |
| `.etudes/sprints/` | Existing | A1-A8, B1-B8, C1-C8 sprint files |
| `.etudes/parking-lot.md` | Existing | Unchanged behavior |
| `.etudes/off-sprint.md` | Existing | Logs: pilot pauses, DSA overruns, debt-only audits, remediation sprints |
| `.etudes/retrieval-cards.md` | Existing, extend | +3-5 cards per sprint |
| `.etudes/math-debt.md` | **NEW** | Active + repaid math debts |
| `.etudes/notes/scaling-book-progress.md` | **NEW** | Per-exercise checklist |
| `.etudes/notes/rl-agents-workshop.md` | **NEW (A1)** | RL Agents workshop annotation |
| `.etudes/notes/dsa-complexity-notes.md` | **NEW** | Saturday mock OA reflections |
| `.etudes/notes/papers/` | **NEW dir** | Per-paper annotation notes |
| `.etudes/notes/papers/_index.md` | **NEW** | Master paper index |
| `.etudes/notes/submission-signoffs/` | **NEW dir** | Per-arxiv-submission Gate checklist signoffs |
| `.etudes/notes/ai-residue-grep-patterns.md` | **NEW** | Forbidden-pattern grep target |
| `.etudes/notes/citation-verification-template.md` | **NEW** | Per-citation verification log template |
| `.etudes/replans/` | **NEW dir** | Job-start replan, pilot scope, life-event replans |
| `.etudes/retros/` | Existing | Sprint retros |

### 10.2 Sprint cadence

5-day weekday sprint (Mon-Fri) + Saturday lab day + Sunday rest. Existing `sprint-current.md` template stays. New rule: Saturday's plan is set at Friday closeout; lives in a separate Saturday-block section.

### 10.3 Sprint 0: lockin v2-revised (2 weeks)

**Why:** "Janky slog" prevention. The user has v1 (built, ~278 LoC) + a v2 spec (LC tracker + editor + rubric reader) never built. Merging v2 features with a responsive layout creates the daily-driver app for the curriculum.

**Timing:**

| Date | What |
|---|---|
| Thu 2026-05-21 | Sprint 2 Day 5 as planned (Mini-Mock #1 + hashmap-explainer ship) |
| Fri 2026-05-22 | Sprint 2 retro + Sprint 0 soft prep (stack decision; v1 audit; mobile-first patterns reading) |
| Sat-Sun 2026-05-23/24 | Weekend rest |
| **Mon 2026-05-25** | **Sprint 0 Day 1 formal start** |
| Fri 2026-06-05 | Sprint 0 Day 10 |
| Sat 2026-06-06 | Sprint 0 final Saturday — deploy + cutover from v1 |
| Sun 2026-06-07 | Rest |
| **Mon 2026-06-08** | **Phase A Sprint A1 formal start** |

**Sprint 0 structure (10 weekdays + 2 Saturdays):**

| Day | Theme | Done = |
|---|---|---|
| 1 (Mon) | Audit v1 + stack decision | v1 inventory documented; stack confirmed |
| 2 (Tue) | Responsive layout scaffold | Mobile + desktop layouts working; nav functional |
| 3 (Wed) | Port v1 Today pane | Today pane functional with `sprint-current.md` driving content |
| 4 (Thu) | LC tracker pane | NeetCode 150 list + checkbox + `.etudes/lc-progress.json` persistence |
| 5 (Fri) | Polish week-1 + Saturday plan | Today + LC panes solid; Saturday's mid-build target set |
| **Sat 1** | Mid-build ship | localhost deploy; week 1 features functional |
| 6 (Mon) | Rubric pane | Read-only render of `30-day-rubric.md` with progress dots |
| 7 (Tue) | Editor pane part 1 | CodeMirror 6 integrated; opens `.py` files |
| 8 (Wed) | Editor pane part 2 | Runs `python3 -m unittest` in sandboxed subprocess |
| 9 (Thu) | Transitions + responsive polish | No janky transitions; mobile UX final |
| 10 (Fri) | Bug bash + deprecation prep | All flows tested; v1-deprecation note ready |
| **Sat 2** | **Final cutover ship** | v2-revised becomes default; v1 archived; commit + tag |

**Hard constraints:**

1. **10 weekdays + 2 Saturdays is the budget.** If editor pane incomplete by Day 10, ship without it; parking-lot it. Phase A1 starts Monday regardless.
2. **No new features beyond v2 spec + responsive layout.** No charts, dashboards, AI integrations.
3. **Markdown remains source of truth.** App is a layer.
4. **Skip-with-friction stays.** v1's "the task is the work, not the meta-tooling" philosophy survives.
5. **If you decide mid-Sprint 0 the fork isn't worth it: stop, log, fall back to v1.** Phase A1 starts on schedule regardless.

### 10.4 Sprint file template

```markdown
# Sprint AN: <title>

**Why this sprint exists:** ...
**Started:** YYYY-MM-DD
**Rules:** (carry-forward + any sprint-specific)

## Day 1: <theme>
- [ ] task | Done = ...

[Days 2-5 identical structure]

## Saturday Lab Day (set Friday closeout)
- [ ] (set on Friday) The week's heaviest ship task: <will be filled in>
- [ ] (set on Friday) Saturday DSA: <mock OA Day N or stretch problem>
- [ ] (set on Friday) Oracle critique: artifact = <which one>

## What this sprint ships
- artifact 1: ...
- artifact 2: ...

## End-of-sprint retro
- (filled in Sunday eve)
```

### 10.5 What `.etudes/` looks like at Month 6

```
.etudes/
├── profile.md                       (11 rules)
├── sprint-current.md                (most likely Sprint C8 by then)
├── retrieval-cards.md               (~100-120 cards)
├── parking-lot.md
├── off-sprint.md                    (full audit trail)
├── math-debt.md                     (ideally < 3 active)
├── last-seen.json
├── lc-progress.json
├── sprints/                         (~26 archived sprint files)
├── notes/
│   ├── scaling-book-progress.md
│   ├── rl-agents-workshop.md
│   ├── dsa-complexity-notes.md
│   ├── ai-residue-grep-patterns.md
│   ├── citation-verification-template.md
│   ├── papers/
│   │   ├── _index.md
│   │   └── (~30-40 per-paper notes)
│   └── submission-signoffs/
│       ├── 2026-MM-DD-lachesis-signoff.md
│       └── 2026-MM-DD-gamebench-signoff.md
├── retros/                          (8 phase + sprint retros)
└── replans/                         (any life-event replans)
```

---

## 11. Reading + Literature Canon

### 11.1 Reading cadence (weekly)

| Cadence | What | Where |
|---|---|---|
| 1 deep paper / week | Full read + derivations + annotation note | Saturday theory block (2 hrs) + Wed weekday carry-over |
| 2-3 skim papers / week | Abstract + intro + figures + headline (30 min each) | Weekday theory blocks |
| 1 practitioner blog post / week | Read + cross-reference | Light, ad-hoc |
| 1 frontier-fresh paper / week (B5+) | HF Trending / ML Papers of the Week / Alignment Forum | Replaces one skim slot |

Weekly total: ~6-8 hrs reading, inside existing theory budget.

### 11.2 Foundations canon (Phase A primary)

> **Phase A read-depth target (revised per Oracle C1):** 4 papers at **Deep** depth (full derivations) + the rest at **Read** or **Skim** per §11.9 taxonomy. Not 10 deep. Default deep candidates: Vaswani, Chinchilla, Kaplan, Llama 2.

| Paper | Year | Phase A read order |
|---|---|---|
| Attention Is All You Need — Vaswani et al. | 2017 | A1 deep |
| Scaling Laws for Neural Language Models — Kaplan et al. | 2020 | A4 deep |
| Chinchilla / Training Compute-Optimal LLMs — Hoffmann et al. | 2022 | A4 deep |
| Language Models are Few-Shot Learners (GPT-3) — Brown et al. | 2020 | A6 deep |
| GPT-2 — Radford et al. | 2019 | A6 skim |
| Llama 2 technical report — Touvron et al. | 2023 | A7 deep |
| InstructGPT — Ouyang et al. | 2022 | A7 skim |
| The Illustrated Transformer — Jay Alammar | — | A1 skim companion |
| Reiner Pope Dwarkesh interview | 2024 | A3 prereq (Vlad's instruction) |
| Scaling Book — jax-ml.github.io | live | A3-A4 chapters; every exercise |

### 11.3 Spine canon (Phase B primary)

Papers Gamebench preprint must engage with in Related Work:

| Paper | Why it matters |
|---|---|
| Goodhart's Law in RL — Krakovna | Direct theoretical foundation for Proxy Gap |
| Open Problems and Fundamental Limitations of RLHF — Casper et al. | RLHF taxonomy gamebench operates inside |
| Discovering LM Behaviors with Model-Written Evaluations — Perez et al. (Anthropic) | Eval-design methodology gamebench builds on |
| Specification gaming examples — DeepMind blog (Krakovna) | Failure-mode taxonomy precedent |
| MACHIAVELLI Benchmark — Pan et al. | Closest prior art to gamebench's spirit |
| GAIA: General AI Assistants Benchmark — Mialon et al. | Modern agent benchmark methodology |
| AgentBench — Liu et al. | Agent eval methodology survey |
| SmartPlay — Wu et al. | LLM-as-game-agent eval (close cousin) |
| HELM — Liang et al. | Eval methodology canon |
| BIG-bench — Srivastava et al. | Eval methodology canon |
| Sleeper Agents — Hubinger et al. (Anthropic) | Adversarial failure-mode case |
| Sycophancy in Vision-Language Models — Sharma et al. | Specific failure mode similar to gamebench |

### 11.4 Kernel/systems canon (Phase B5 sidetrack)

| Paper | Read depth |
|---|---|
| Flash Attention 1 — Dao et al. | Deep |
| Flash Attention 2 — Dao | Deep |
| Flash Attention 3, 4 — Dao + co. | Skim |
| ThunderKittens — Spector et al. | Deep (Vlad-called-out) |
| LLM.int8() — Dettmers et al. | Deep |
| QuiP / QuiP# / QTIP — De Sa group | Skim 1 + Deep 1 |
| AQLM | Skim |
| SnapKV | Skim |
| Barbarians at the Gate | Skim (Vlad's meta-recommendation) |
| CuTe DSL docs — NVIDIA | Reference for Pallas exercise |
| Pallas tutorial — Jax docs | Reference for Pallas exercise |

### 11.5 Frontier canon (B5+, fresh)

1 frontier paper / week. Sources: HuggingFace Papers, ML Papers of the Week (DAIR.AI), Alignment Forum, Twitter/X researcher follows (curated 30-50 accounts by end of Phase B).

### 11.6 Practitioner blogs

| Blog | Author | Focus |
|---|---|---|
| lilianweng.github.io | Lilian Weng | Attention, RLHF, agents |
| karpathy.ai | Andrej Karpathy | Neural networks, LLMs, autoresearch |
| vladfeinberg.com | Vlad Feinberg | Pretraining, kernels, career |
| huyenchip.com | Chip Huyen | Production ML, systems |
| jalammar.github.io | Jay Alammar | Visual explanations |
| magazine.sebastianraschka.com | Sebastian Raschka | LLMs, RLHF alternatives |
| concurrencyfreaks.blogspot.com | Pedro Ramalhete | Concurrent algorithms (Phase B5) |

### 11.7 Books (reference, not cover-to-cover)

| Book / Course | When |
|---|---|
| Raschka, *Build a Large Language Model (From Scratch)* | Phase A reference |
| Chip Huyen, *Designing Machine Learning Systems* | Phase B-C |
| Chip Huyen, *AI Engineering* | Phase C |
| Deisenroth/Faisal/Ong, *Mathematics for ML* | Math debt-repay reference |
| Scaling Book (Vlad's prescription) | Phase A canon (every exercise) |
| **NeetCode 150 roadmap** (neetcode.io; Pro lifetime owned) | Phase A-C DSA spine + video explanations |
| **NeetCode System Design course** (Pro-unlocked) | Phase A+ ambient sprinkle (1 video/wk); Phase C6 primary |

### 11.8 Annotation system

Per-paper note: `.etudes/notes/papers/YYYY-MM-paper-shortname.md` with frontmatter (title, authors, year, read_depth, read_date, cites_in_artifact) and sections (headline claim, why I read this, key figures, math derivations attempted, math-debt triggered, cross-references, what would I cite this for, open questions).

Index file `.etudes/notes/papers/_index.md` — flat chronological list with 1-line summaries.

### 11.9 Reading depth taxonomy

```
1. Skim (5-10 min):  title → abstract → conclusion → figures
   - YES informs current sprint → escalate to Read
   - NO → parking-lot.md

2. Read (30-60 min):  intro → methods → results → discussion
   - Need to re-derive main result? YES → escalate to Deep
   - NO → annotation note at "Read" depth

3. Deep (3-4 hrs, Saturday):  every section, derivations attempted
   - Math-debt triggered as needed
   - Full annotation note
```

### 11.10 Paper club / external engagement (Phase B+)

- Weekly (B1+): 1 substantive Twitter/X engagement with a paper author (NOT "great work!"). Logged in `engagement-log.md`.
- Monthly: Attend 1 virtual reading group OR write 1 thread summarizing a paper.
- C7: Curated "researchers I follow + why" doc for research statement.

### 11.11 Anti-patterns

1. Skimming everything, deep-reading nothing → 1-deep-per-week minimum
2. Deep-reading everything → depth taxonomy decision tree
3. Annotation notes that are just paper summaries → ≥1 derivation attempt per Deep note
4. Reading list grows without bound → weekly Sunday-rest parking-lot drain (5 min)
5. Frontier-paper-of-week becomes "whatever's trending" → must connect to current sprint

---

## 12. Public Artifacts + Identity

### 12.1 Terminal portfolio (Month 6)

```
Keeks.dev (or your domain) ────► single-page portfolio
│
├── arxiv preprint #1: Lachesis silence-battery
├── arxiv preprint #2: Gamebench v1
├── github.com/<you>/gamebench
├── Blog: 4-6 essays at depth
├── 10M Jax transformer + Chinchilla derivation
├── Pallas MoE kernel writeup
├── DPO from-scratch + lm-eval-harness PR
└── 1-page research statement
```

### 12.2 Digital identity components

- **Personal site**: single-page portfolio, set up before A1 (<2 hrs), 1-paragraph "what I work on" + pinned artifacts + blog
- **GitHub profile**: pin `gamebench` + `lockin`; profile README
- **Twitter/X**: weekly substantive engagement from B1+; announcement threads per artifact ship; monthly essay-thread; never quote-tweet-dunk
- **arxiv author page**: lives at `arxiv.org/a/<surname>_<initial>_1` once preprint #1 lands
- **LinkedIn**: update once per phase end
- **HuggingFace profile**: optional

### 12.3 Cold outreach mechanics (C8)

10 researchers + 5 agent infra cos + 3 frontier labs = 18 outreach contacts in 3 weeks. Selection criteria: recent (12 mo) relevant work; at frontier lab / research org; cites concepts your work cites; publicly engages with strangers' research.

Email template (own voice, ~4-5 sentences, <100 words):
1. Specific 1-sentence ref to their recent work
2. 1-sentence: what you've shipped that connects (with link)
3. 1-sentence: specific question OR feedback you'd value 30 min on
4. 1-sentence: "no obligation; here's my arxiv page"
5. Sign-off

Cadence: 2 outreach emails/day during C8. No batch. No follow-up before 14 days.

### 12.4 Networking cadence

| Phase | Activity | Frequency |
|---|---|---|
| A1-A8 | 1 practitioner blog / week | Weekly ambient |
| B1-B4 | + Substantive Twitter engagement | Weekly (1/week) |
| B5-B8 | + 1 virtual reading group / month | Monthly |
| C1-C5 | + Build followed-researcher list | Weekly curation |
| C6-C8 | + Cold outreach | 18 contacts in 3 weeks |

### 12.5 Anti-patterns

1. Posting daily, shipping monthly → invert ratio
2. Twitter engagement as paper-reading substitute → must show you've read
3. Polishing portfolio before content exists → ship artifacts first
4. Cold outreach without artifacts → wait until C8
5. "Personal brand" framing → frame as "I'm shipping technical work and writing honestly"

---

## 13. Publication Safety Protocol (6 gates)

### 13.1 Why this section exists

arxiv announced (Ars Technica, May 15, 2026) that submitters of "AI-generated hallucinations" face a 1-year submission ban + permanent peer-review requirement. Specific triggers: hallucinated references, LLM meta-comments, unfilled placeholders, incorrect references, fabricated content. All listed authors are responsible.

Given v2 relies heavily on AI-assisted shipping, the Publication Safety Protocol is the dedicated layer preventing AI residue from reaching arxiv submissions.

### 13.2 Gate sequence

| # | Gate | When | Time |
|---|---|---|---|
| 0 | Pre-Writing Check | Before drafting | 1-2 hrs |
| 1 | Citation Verification | After drafting, before peer review | 2-3 hrs |
| 2 | AI-Residue Scrub | After drafting, before peer review | 1-2 hrs |
| 3 | Math + Reproducibility | After drafting, before peer review | 2-3 hrs |
| 4 | Human Peer Review (mandatory, aspirational) | After Gates 1-3 clean | 7-10 days |
| 5 | Cooling-Off (7 days) | After Gate 4 feedback incorporated | 7 days |
| Submit | Authorship signoff + post | After Gate 5 fresh re-read | 30 min |

### 13.3 Gate 0 — Pre-Writing Check

Don't open the empty `.tex` or `.md` until:
- [ ] Results frozen (no "TODO: rerun")
- [ ] Citations pre-read (every paper in `_index.md` with annotation)
- [ ] Figures reproducible (committed scripts regenerate exact figures)
- [ ] Math pre-derived (math-debt log shows zero for this paper)
- [ ] Claim → evidence map (every "we show X" has table/figure/derivation)
- [ ] Outline Oracle-critiqued

If any fails: fix first. Don't draft on incomplete priors.

### 13.4 Gate 1 — Citation Verification

For every citation:
- [ ] Paper exists at URL listed (click and verify)
- [ ] In `_index.md` (you actually read it)
- [ ] Supports the specific claim attached (re-read the section)
- [ ] Author + year + venue match exactly
- [ ] DOI / arxiv ID resolves to same paper

Each citation gets a comment: `<!-- verified 2026-MM-DD against arxiv.org/abs/XXXX -->`. Forbidden: AI-generated unverified citations.

### 13.5 Gate 2 — AI-Residue Scrub

Read manuscript looking for:

| Pattern | Why |
|---|---|
| "Here is a..." / "Below is a..." | LLM meta-talk |
| "Certainly," / "I'd be happy to" | LLM tone |
| "the data in this table is illustrative" | Placeholder |
| "fill in the real numbers" / "[Replace with X]" | Placeholder |
| "Various", "diverse", "comprehensive", "robust" filler | LLM default vocab |
| Bullet lists where prose fits | LLM formatting |
| "As we have seen..." | LLM redundancy |
| Numbers without primary source | Hallucination risk |
| Generic intros applicable to any paper | LLM filler |
| "In conclusion, this paper..." | LLM closing |

Literal grep for each. Voice check: does it sound like you?

### 13.6 Gate 3 — Math + Reproducibility

For every numerical claim:
- [ ] Reproducible from committed code (link script + commit hash in appendix)
- [ ] Math underneath derived (math-debt log empty)
- [ ] Equation matches `papers/` annotation
- [ ] CIs / significance computed from data, not eyeballed
- [ ] Figure data matches table data

**Reproducibility packaging (added per Oracle M2):**
- [ ] Dependency lockfile committed (`requirements.txt` / `pyproject.toml` with pinned versions)
- [ ] Exact run commands for each experiment documented in `repro/` directory
- [ ] Seed policy documented (which seeds used, how to reproduce variance, deterministic where possible)
- [ ] Artifact directory structure documented in repo README (where outputs land)
- [ ] One-command rerun for main tables/figures (e.g., `make figures` or `python reproduce.py`)

Forbidden: numbers that "look right"; "approximately N%" without computed N; p-values without test statistic + DOF; figures not regenerable from committed code.

### 13.7 Gate 4 — Human Peer Review

Find ONE researcher to read cover-to-cover. Candidates: Twitter engagement contact (Phase B+); cold-outreach contact who agreed; friend with relevant domain; paid review service (Rubriq, Peer Communities In) worst case.

**Oracle does NOT count.** Reviewer gets ≥7 days. Asked specifically: "anything suspicious for AI residue? hallucinated citations? unsupported claims?"

If no reviewer available: paper sits. **You don't submit alone.**

**Revised per Oracle C2: Plan for 2 reviewers (primary + backup) and pre-authorize paid technical review as redundancy, not last-resort.** Reviewer sourcing starts in **Sprint A2**, not Phase B. Treat "reviewer booked" as a Phase A deliverable. If primary stalls beyond the agreed commitment window (≥7 days no response on read), the backup or paid review service triggers automatically. Do NOT wait until paper-frozen to start sourcing.

### 13.8 Gate 5 — Cooling-Off (7 days)

Once Gates 1-4 clean, paper sits 7 days untouched. Day 7: fresh eyes re-read, re-run Gates 1-3. Anything new → fix, wait 24 hrs, re-check, submit. Non-negotiable.

### 13.9 Authorship signoff

Before clicking submit, sign in commit history at `.etudes/notes/submission-signoffs/2026-MM-DD-<paper>-signoff.md`:

> "I take full responsibility for every claim. I have personally checked every citation, equation, number, figure. If I am wrong, the consequence is my 1-year arxiv ban and reputational damage. I accept that risk knowingly."

### 13.10 A8 + C5 schedule shifts

**Phase A8 (Lachesis):**
- Days 1-4: Oracle critique; Gate 3 cleared
- Day 5: Gates 1+2 cleared; sent to peer reviewer
- Saturday: KPI Garden baselines runnable

**Phase B Sprint B1:**
- Days 5-7: peer feedback incorporated; Gate 5 (7-day cooling) starts
- Days 12-14: Gates 1-3 fresh re-read; signoff; **arxiv submit Lachesis**

**Phase C5 (Gamebench):**
- Days 1-3: Oracle final critique; abstract iteration
- Day 4: Gates 1+3 cleared
- Day 5: Gate 2 cleared; sent to peer reviewer
- Saturday: paper frozen; Gate 5 starts

**Phase C6:**
- Days 5-7: peer feedback incorporated
- Days 12-14: fresh re-read; signoff; **arxiv submit Gamebench**

Both preprints live by Month 6.

### 13.11 Non-arxiv artifacts (lighter)

Blog posts / READMEs / Twitter threads: Gate 2 applies; Gate 1 if citing papers; skip Gate 4 (informal review for Twitter); overnight cooling minimum.

### 13.12 Anti-patterns

1. "It's just a preprint" → arxiv policy is *specifically* about preprints
2. "I'll have AI help me check for AI tells" → defeats Gate 2
3. "Reviewer didn't catch anything so it's fine" → Gate 5 is the second human check (future-you); both required
4. "I'll submit and pull it down if there's an issue" → withdrawal doesn't undo a ban
5. "This is too much overhead" → vs 1-year ban + permanent peer-review requirement

---

## 14. Updated profile.md Rules (consolidated 11)

Replace existing profile.md rules block with:

1. **No skipping the math ramp** — folded into agent-work spine via gates + Scaling Book
2. **Every sprint ships something** — Saturday lab day is the ship anchor
3. **New course/resource ideas → `parking-lot.md`**, not mid-sprint
4. **Prefer hints over solutions**; AI allowed for "what you already know how to do"
5. **Math-debt cap = 3 active**; exceed → pause new builds, repay 2 oldest
6. **Saturday is lab day** — 8 hrs deep work + ship. Friday closeout sets Saturday's plan.
7. **Pilot opportunity trigger** — if a buyer surfaces, pause 1 weekday, scope via pilot-offer-spec runbook, log in `.etudes/off-sprint.md`
8. **DSA overrun = mastery only** — anxiety-driven overruns escalate; mastery-driven overruns logged with justification
9. **Job-start trigger** — pause 1 weekday, replan via `.etudes/replans/`
10. **Sunday is sacred** — no checkins, no commits, no DSA
11. **Public-facing artifacts go through the 6-gate Publication Safety Protocol** — arxiv preprints get all 6 gates; blog posts/Twitter threads get Gates 0+1+2; authorship signoff mandatory before arxiv submit
12. **Return-to-Work Minimal Reset Protocol** — day-after-a-miss runs 30-minute small-win procedure (§8.6), then resume missed work the *following* day. No debt-repay, no logs, no critique in the reset session. Pure momentum restoration.

---

## 15. File Inventory (`.etudes/` Changes)

**Existing, extended:**
- `.etudes/profile.md` — 11 rules
- `.etudes/sprint-current.md` — Saturday lab day section in template
- `.etudes/retrieval-cards.md` — +3-5 cards per sprint
- `.etudes/parking-lot.md` — unchanged behavior
- `.etudes/off-sprint.md` — logs more event types
- `.etudes/sprints/` — new sprint files (Sprint 0, A1-A8, B1-B8, C1-C8)
- `.etudes/retros/` — populated as sprints complete

**New files:**
- `.etudes/math-debt.md`
- `.etudes/notes/scaling-book-progress.md`
- `.etudes/notes/rl-agents-workshop.md`
- `.etudes/notes/dsa-complexity-notes.md`
- `.etudes/notes/ai-residue-grep-patterns.md`
- `.etudes/notes/citation-verification-template.md`

**New directories:**
- `.etudes/notes/papers/` + `_index.md`
- `.etudes/notes/submission-signoffs/`
- `.etudes/replans/`

---

## 16. Calendar (Sprint 0 → C8)

| Period | Sprint | Calendar dates |
|---|---|---|
| Bridge | Sprint 2 Day 5 + retro + Sprint 0 prep | Thu 2026-05-21 → Sun 2026-05-24 |
| Sprint 0 | lockin v2-revised | Mon 2026-05-25 → Sun 2026-06-07 |
| **Phase A** | | |
| A1 | Lachesis Stats + RL Workshop | Mon 2026-06-08 → Sun 2026-06-14 |
| A2 | Lachesis Preprint v0.1 + Samsara Audit | Mon 2026-06-15 → Sun 2026-06-21 |
| A3 | Jax + Scaling Book Start + KPI Garden Scaffold | Mon 2026-06-22 → Sun 2026-06-28 |
| A4 | Scaling Book Continued + Lachesis Polish | Mon 2026-06-29 → Sun 2026-07-05 |
| A5 | 10M Transformer + KPI Garden Engine | Mon 2026-07-06 → Sun 2026-07-12 |
| A6 | Addition Task Training + KPI Garden Scenarios | Mon 2026-07-13 → Sun 2026-07-19 |
| A7 | Chinchilla Derivation + Samsara Tech Report | Mon 2026-07-20 → Sun 2026-07-26 |
| A8 | Lachesis Draft v1 + KPI Garden Baselines | Mon 2026-07-27 → Sun 2026-08-02 |
| **Phase B** | | |
| B1 | KPI Garden v1 Completion + Lachesis Submission | Mon 2026-08-03 → Sun 2026-08-09 |
| → | **Lachesis arxiv LIVE** | ≈ Wed 2026-08-12 |
| B2 | Lachesis → PragmaticFailureInstrument | Mon 2026-08-10 → Sun 2026-08-16 |
| B3 | Samsara → ExplorationFailureInstrument | Mon 2026-08-17 → Sun 2026-08-23 |
| B4 | Cross-instrument Harness Infrastructure | Mon 2026-08-24 → Sun 2026-08-30 |
| B5 | Kernel Literacy Sidetrack | Mon 2026-08-31 → Sun 2026-09-06 |
| B6 | Post-training Depth (DPO + RLHF) | Mon 2026-09-07 → Sun 2026-09-13 |
| B7 | KPI Garden Baselines Run + First Findings | Mon 2026-09-14 → Sun 2026-09-20 |
| B8 | Cross-instrument Experiments + Phase B Retro | Mon 2026-09-21 → Sun 2026-09-27 |
| **Phase C** | | |
| C1 | Math-debt Repay + Paper Outline + Related Work | Mon 2026-09-28 → Sun 2026-10-04 |
| C2 | Paper Draft v0.1 | Mon 2026-10-05 → Sun 2026-10-11 |
| C3 | Paper Draft v0.2 + Additional Experiments | Mon 2026-10-12 → Sun 2026-10-18 |
| C4 | Public Repo Polish + Prime Intellect | Mon 2026-10-19 → Sun 2026-10-25 |
| C5 | Paper Draft v1 + Gates 1-4 Cleared | Mon 2026-10-26 → Sun 2026-11-01 |
| C6 | ML System Design + Gamebench Submission | Mon 2026-11-02 → Sun 2026-11-08 |
| → | **Gamebench arxiv LIVE** | ≈ Wed 2026-11-11 |
| C7 | Research Discussion Prep | Mon 2026-11-09 → Sun 2026-11-15 |
| C8 | Application Push + Commercial Outreach + Retro | Mon 2026-11-16 → Sun 2026-11-22 |

**Total span**: 2026-05-21 → 2026-11-22 ≈ 6 months + 1 day. Both arxiv preprints LIVE by Mon 2026-11-09.

---

## 17. Success Criteria

By Month 6 (~2026-11-22):

**Publishing identity:**
- 2 arxiv preprints LIVE
- Public `gamebench` repo
- 4-6 blog posts at depth
- ~30-40 papers in `_index.md`
- ~30-50 substantive Twitter engagements

**Technical readiness:**
- 10M Jax transformer trained (screen-recorded, outreach-ready)
- Chinchilla derivation by hand
- Pallas MoE kernel writeup OR Flash Attention deep-read
- DPO from-scratch
- lm-eval-harness custom task
- Scaling Book ≥80% completion
- Phase A + B + C mastery gates passed

**System design readiness:**
- Whiteboard training pipeline + inference stack + eval harness for 70B (each ≤ 30 min)
- 60-min research discussion on own paper + 1 frontier-lab paper
- 1-page research statement

**Interview-ready DSA:**
- 60-day rubric complete + maintenance done
- Mock OA pass rate ≥ 80%
- Pattern recognition <2 min consistent

**Outreach:**
- frontier-lab fellowship and residency programs — submitted
- Cold outreach to 10 researchers + 5 agent infra cos + 3 frontier labs

**Output slowdown resistance:**
- Math-debt log ≤ 3 active
- No silent skips (every parked sprint logged)
- 6-month retro identifies plan v3

---

## 18. Open Risks

| Risk | Trigger | Mitigation |
|---|---|---|
| Job starts mid-curriculum | Offer accepted | Rule 9; replan in `.etudes/replans/` |
| Pilot opportunity arrives | Buyer surfaces | Rule 7; scope via pilot-offer-spec runbook |
| Math debt compounds | 8+ active debts | Section 8.4: 5-day remediation sprint |
| KPI Garden scope overflow | A8 doesn't land baselines | Push to B1; log it |
| Human peer reviewer unavailable | No reviewer for Gate 4 | Build relationships B1+; paid service fallback; otherwise paper sits |
| arxiv ban event | Gate 5 missed an AI tell | 6 gates + signoff prevent; recoverable via peer-review track |
| Output slowdown / parked sprint | Day 3 failure pattern | Drop to 3 hrs; log to off-sprint; don't power through |
| Plan v3 = "I rest" | End of C8 with no continuation | C8 retro explicitly forbids |

---

## 19. Relation to Other Specs

| Spec | Relation |
|---|---|
| `2026-03-31-ml-research-engineer-curriculum-design.md` | **Deprecated by this spec.** Original = broader-scope reference. Add deprecation header pointing to v2. |
| `2026-04-21-lockin-mvp-spec.md` | v1 lockin spec (built). v2-revised supersedes daily-driver use; v1 docs remain. |
| `2026-05-17-harness-app-v2-spec.md` | v2 lockin spec (never built). Implementation deferred to Sprint 0 of this curriculum. |
| `2026-03-31-curriculum-app-design.md` | Future public Next.js product. Unchanged. |
| Gamebench docs (`~/SAA-day/gamebench/docs/`) | iclr-2026-gamebench-research-map.md, KPI Garden v1 spec, pilot-offer spec, positioning — all gamebench-authoritative; v2 curriculum scaffolds implementation. |
| Samsara `~/SAA-day/samsara/` | Continued in Phase A; folded into ExplorationFailureInstrument in Phase B. |
| Lachesis `~/SAA-day/cryptoloom/` | Continued in Phase A; folded into PragmaticFailureInstrument in Phase B. |

---

## 20. Resources Index

### Article driving v2
- Vlad Feinberg, "How to Land a Frontier Lab Job" (May 10, 2026) — vladfeinberg.com

### Driving constraint (arxiv policy)
- Ars Technica, "Send the arXiv AI-generated slop, get a yearlong vacation from submissions" (May 15, 2026)

### Foundational courses (Scaling Book canon)
- Scaling Book: jax-ml.github.io/scaling-book (every exercise)
- Reiner Pope Dwarkesh interview
- Jax tutorials: docs.jax.dev/en/latest/notebooks/thinking_in_jax.html

### Frontier-lab-relevant resources
- workatafrontierlab.com (Phase C6)
- HuggingFace Ultra-Scale Playbook
- EleutherAI lm-evaluation-harness
- Prime Intellect Environments Hub (Phase C4)

### Video / external annotations
- RL for Agents Workshop (youtube.com/watch?v=cixmqTsi2A4) — Phase A1

### Practitioner blogs
- lilianweng.github.io, karpathy.ai, vladfeinberg.com, huyenchip.com, jalammar.github.io, magazine.sebastianraschka.com, concurrencyfreaks.blogspot.com (Phase B5)

### Application targets (Phase C8)
- a frontier-lab fellowship program (next cycle)
- a frontier-lab residency program
- research-lab residency programs
- Meta AI Residency

### Commercial outreach targets (Phase C8)
- 5 agent infra cos (Tier 2.5 per gamebench pilot-offer-spec)
- 3 frontier labs (Tier 1)
- Trade-for-citation research engagements (Tier 4)

---

**End of spec.** Next: dispatch `spec-document-reviewer` subagent; iterate as needed; transition to `writing-plans` skill once approved.
