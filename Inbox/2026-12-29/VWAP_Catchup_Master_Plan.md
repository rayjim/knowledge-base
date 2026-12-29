# VWAP Catch-up Optimization — Master Execution Plan

**Project owner:** Algo Dev Research  
**Plan date:** 2026-12-29  
**Status:** Phase 0 reported complete by the research owner; artifacts and exit criteria to be reconciled locally. Phase 1–4 not yet verified.  
**Purpose:** The persistent project roadmap for the Coding Agent, from discovery through final stakeholder presentation.  
**Companion:** VWAP_Catchup_Optimization_Research_Plan.html (the original research specification). This plan governs execution sequencing and checkpoints; verified production evidence takes precedence over working hypotheses.

## 1. Project objective and non-negotiable principles

Evaluate VWAP Catch-up Trigger, Target, and Price Cap to identify an understandable, defensible configuration offering better execution cost and/or operational behavior without unacceptable progress or completion risk. The project is successful if it provides a well-supported decision, including retaining the current baseline if no candidate passes.

- Reuse the existing tick-data retrieval project, its data adapters, approved query paths, missing-data recovery and cache conventions. KDB and Redis DBI one-minute volume are supporting/complementary sources; never repeatedly pull the same tick data for each experiment.
- Keep original production code and data sources read-only. Do not deploy, submit orders, change production parameters, expose credentials or export confidential data outside approved systems.
- Do not design a full simulator unless needed and supported. Prefer observed diagnostics and local opportunity analysis; only produce counterfactual cost estimates if the data and validated model support them.
- Distinguish observed facts, modelled estimates, assumptions, unknowns and recommendations. No result or performance claim may be invented.
- Use the smallest sufficient implementation: one research agent, reproducible scripts and a persistent progress record. Optional independent reviewer after meaningful milestones; do not create a complex agent orchestration layer.
- Final presentation is straightforward (6–8 slides), but supporting methodology is auditable.

## 2. Working experimental scope (to reconcile with Phase 0)

| Factor | Candidate values | Notes |
|---|---|---|
| Trigger delta | 1, 2, 3, 5 percentage points of parent quantity | R(t) - delta × Q; confirm exact units and production trigger/exit conditions |
| Target alpha | 0, 0.5, 1 | Min / Midpoint / Reference; optional 0.25/0.75 in a local sensitivity |
| Price Cap | Legacy same-side 30 bps; opposite 0 bps; opposite 3 bps; opposite 1 tick | Confirm Bid/Ask anchors, Sell symmetry, valid tick rounding and existing hard protections |
| Core grid | 4 × 3 × 4 = 48 | Include exact production baseline separately if not already in grid |
| Primary population | Ordinary VWAP, continuous trading, stable parent quantity and known baseline version | Separate MaxVol, Sharpening, Limit, Amend/Reschedule, auctions and special cases |

These are research candidates, not verified production definitions. The completed Phase 0 evidence must resolve differences in existing Min versus Midpoint targets, MaxVol-specific targets and buffers. Keep a verified exact baseline; never silently rewrite it.

Definitions for the normal case: Q = parent quantity, R(t) = scheduled cumulative quantity, E(t) = executed quantity, M(t) = max(0, R(t) - delta × Q), C(t) = M(t) + alpha × (R(t) - M(t)). Theoretical need = max(0, C(t) - E(t)). Actual sendable quantity must account for pending/outstanding, remaining quantity, lot rounding and other hard budgets.

Buy cap candidates are bid × (1+0.003), ask, ask × (1+0.0003), or one legal price level above ask. Sell candidates are ask × (1-0.003), bid, bid × (1-0.0003), or one legal price level below bid. Apply actual confirmed conventions and protective rounding, client limit and existing spread/risk constraints. Opposite-side price protection bounds extra walk, not total spread cost.

## 3. Persistent project management

Install or merge this plan into the existing research project as MASTER_PLAN.md. Do not replace existing repository instructions, code or Phase 0 reports. If the repository already has an equivalent roadmap, merge the plan there and record the actual canonical path.

Maintain a single lightweight PROGRESS.md at the same level (or reuse an existing equivalent). This is the source of truth for execution status. Use existing project folders and naming conventions first.

| File / area | Responsibility |
|---|---|
| MASTER_PLAN.md | Stable roadmap: scope, phases, task IDs, exit criteria and operating rules |
| PROGRESS.md | Current phase, task states, evidence paths, blockers, decisions and exact next action |
| Existing Phase 0 artifacts | Data inventory, baseline specification, code evidence, access and pilot proposal; do not recreate if valid |
| config/ or existing config directory | Baseline, candidate grid, universe and split dates, metric definitions, guardrails, replay assumptions |
| Existing scripts / src / tests | Deterministic data, QA, experiments, figures; use approved libraries |
| Approved data cache and manifest | Partition coverage, source/version, columns, row counts, query reference, missing states; raw data excluded from Git |
| outputs/ or existing artifacts directory | QA, experiment tables, figures, report and presentation outline |

Do not add unnecessary services, vector stores, schedulers, dashboards, multi-agent frameworks or duplicate project skeletons. No automatic production modifications or remote pushes.

PROGRESS.md template (adapt to existing conventions):

```markdown
# VWAP Catch-up Research — Progress
Updated: YYYY-MM-DD HH:MM JST
Canonical plan: MASTER_PLAN.md
Current phase: P0 / P1 / P2 / P3 / P4
Current status: NOT_STARTED / IN_PROGRESS / BLOCKED / VERIFY / DONE
Next task: Pn.xx — exact action
Baseline version / config: [verified path]
Data manifest / coverage: [verified path]
Approved scope and budget: [evidence or pending]
Experiment protocol / split / guardrails: [path or pending]

## Task tracker
| ID | Status | Evidence/output path | Remaining work |
| --- | --- | --- | --- |
| P0.01 | VERIFY | [existing phase 0 report] | Check against plan |
| P1.01 | NOT_STARTED | — | Pilot |
...

## Decision and assumption log
- [date] [decision / rationale / evidence / approval if required]

## Latest validation
- Commands/tests executed, outcomes, data QA, limitations

## Open blockers
- [issue] [impact] [action / owner]

## Next session handoff
- Exact next task, files to read, run command or query, expected output.
- Where to continue from last checkpoint; do not repeat completed work.
```

Status meanings: NOT_STARTED, IN_PROGRESS, VERIFY (artifact exists or owner reports completion, but evidence not validated), BLOCKED, DONE (output exists and task criteria passed). A phase is DONE only if its required tasks and exit gate are satisfied. A reduced-scope decision must be explicit; it is not the same as passing the original gate.

Every session should read MASTER_PLAN.md, PROGRESS.md and the relevant evidence before action; checkpoint after each meaningful task and before ending a session. Record exact scripts, commands, tests, sample coverage and paths sufficient for another session to resume. Never mark an experiment complete because a script ran but results or checks are missing.

## 4. Phase 0 — Reconcile completed discovery (do not restart)

**Initial state:** VERIFY, based on the owner's report that Phase 0 has already been performed. Read the existing artifacts first and map them to these tasks. Mark DONE if supported, fill only specific gaps.

| Task ID | Work | Evidence needed |
|---|---|---|
| P0.01 | Locate existing Phase 0 outputs, research repository instructions and tick retrieval project | Actual paths, commits/versions where available, prior findings and remaining questions |
| P0.02 | Verify production baseline for ordinary VWAP | Exact Trigger/Target/Cap, units, rounding, buffer, state entry/exit, cadence, quantity budgets, code location / version / call path |
| P0.03 | Verify data inventory | Trades, quotes/BBO/depth, historical parent/child/fills, schedule/curves, KDB, Redis minute volume, tick/lot/session metadata; field mapping, access and coverage |
| P0.04 | Verify research scope, known limitations, data retrieval cost and approved limits | Existing proposal, pilot sample, intended universe, approved access and budget |
| P0.05 | Create/merge MASTER_PLAN and PROGRESS, reconcile outputs | Task states and evidence paths, immediate next P1 task, unresolved critical blockers |

**Gate G0:** baseline and source assumptions sufficiently verified for intended pilot; read-only approved access and query limits known; Phase 0 findings carried forward. If only minor documentation is missing, resolve it and proceed. If production semantics, permissions, retrieval budget or necessary source availability are unclear, pause only the affected work and explain precisely what is needed. A partial inventory can still justify a limited pilot if scope and permissions are clear.

## 5. Phase 1 — Data acquisition, normalization and QA

**Goal:** A reliable, reusable dataset and a clear determination of the permitted evidence level. No full historical download before a small pilot validates the extraction and budget.

| Task ID | Work | Expected output |
|---|---|---|
| P1.01 | Reuse approved tick-data adapters and start a small pilot (suggested 1–2 sessions, 5–10 securities, representative parent orders if accessible) | Retrieval command / query reference, source schema mapping, runtime, rows and estimated storage |
| P1.02 | Build or reuse incremental cache; use date/security/venue partitions or existing format, quote initialization lookback and markout buffer | Manifest, deduplication / missing-partition recovery, repeat-run without redundant downloads |
| P1.03 | Normalize event/receive timestamps, security IDs, session/flags, price/share units; establish deterministic sequence and backward as-of joins | Dataset contract, tests and normalized sample |
| P1.04 | Cross-check tick-derived minute volume against KDB/Redis on identical sessions, venue and trade filters | Reconciliation table, explanation of mismatches, coverage matrix and QA report |
| P1.05 | Reconstruct representative parent orders, fills, actual progress, reference and Catch-up events where fields exist | Per-parent traces, side/quantity accounting tests, baseline parity evidence and known discrepancies |
| P1.06 | Identify evidence level and finalize main sample/split; propose expansion estimate and coverage needs | Evidence-level decision, chronological development / holdout dates, eligible population and resource estimates |
| P1.07 | Expand data only in approved bounded chunks; update manifest; rerun automated QA | Reusable research cache, coverage/exclusions, actual resource report |

Recommended starting expansion: approximately 20–30 trading days, 30–60 securities across spread, tick bps, liquidity, volatility, order participation, order duration, side and time of day; adapt to discovered coverage and approved cost. Sample selection may use available minute data before extracting detailed ticks. Holdout must be chronological and fixed before model/config selection; use only information available at each historical decision.

Evidence ladder:
- A: Trade-only feed permits trade/volume analysis; synchronized BBO and decision snapshots permit quote eligibility, spread and local opportunities. Without actual orders/fills, full production behavior is not established.
- B: Minimal counterfactual replay when parent/curve/quote data and a defensible fill model exist. Clearly label simulated fills/costs, exogenous Posting/Dark assumptions, latency and visible liquidity limits. Each configuration has independent state.
- C: Reuse an existing validated integrated simulator if available and justified. Still not causal market impact evidence.

**Gate G1:** pilot passes source/semantic/coverage/quantity checks; data split and evidence level defined; no unauthorized resource use; any expanded data have QA and reproducible manifest. If only Level A is possible, continue on the reduced-scope diagnostic path, with unavailable cost/whole-order conclusions marked BLOCKED, never fabricated.

## 6. Phase 2 — Baseline and independent experiments

**Goal:** Understand the mechanism of each design factor, using identical comparable samples. Start small; widen after results and tests are consistent.

| Task ID | Work | Expected result |
|---|---|---|
| P2.01 | Freeze exact baseline configuration, primary metrics, sample alignment and non-changing logic | Versioned protocol/config; approved or explicit pending risk limits; no future data |
| P2.02 (E0) | Reconstruct actual baseline episodes and historical execution | Actual progress traces, episodes/order, reason codes, quantity, cost where observable and completion |
| P2.03 | Implement or reuse minimal replay only if Phase 1 evidence supports it; test known cases and baseline calibration | Replay contract and tests; sensitivity assumptions; observed/modelled distinction; calibration discrepancy |
| P2.04 (E1 Trigger) | 1/2/3/5 pp; fix other baseline rules. Check frequency, qty/episode, lag, recovery, completion | Paired metric table; episode frequency vs burst size figures; historical crossing diagnostics clearly labelled |
| P2.05 (E2 Target) | Min/Midpoint/Reference; hold Trigger/Cap fixed. Examine hysteresis, repeated trigger interval, Take share and cost/lag | Target comparison and representative progress trajectory; optional 25%/75% local sensitivity |
| P2.06 (E3 Price Cap) | Four cap alternatives on identical eligible snapshots; confirm quote eligibility, additional walk, depth/latency constraints | Eligibility by spread/tick, blocked and partial attempts; modelled cost/deferral only where justified |
| P2.07 | Review metrics, code semantics, paired coverage, uncertainty, traceability, plotting inputs | E0–E3 reports, CSVs, test results, clear hypotheses supported or not supported, phase review |

Required tests include threshold equality/buffer, rounding and units, Buy/Sell symmetry, pending/remaining and risk budgets, episode lifecycle, cancellation/partial fill, no duplicate fills/overfills, quote as-of/no leakage, session boundaries, market volume and reference accounting. Baseline parity must be assessed on representative traces. If exact parity is impossible, quantify and disclose model error before interpreting candidates.

Metrics contract: direction-adjusted VWAP/arrival slippage (positive = worse cost), mid-relative cost and spread/extra walk, cost tails (P95, if supported), lag area (pp·min), behind-reference and fixed-threshold tracking, recovery time, episode frequency/retrigger, Take quantity share and intensity, quote eligibility/fill/block, completion and unfilled quantity, and markout with declared sign/horizon. Compare paired parents or snapshots; report coverage/denominators and uncertainty. Never infer improved cost from selected successful fills or reduced completion alone.

Historical observed paths include the actual Take decisions: changing thresholds on this path can describe crossings, but not prove what would have happened if execution had waited. Future quotes cannot determine current decision. BBO alone does not imply unlimited liquidity. No causal impact claim from replay or markout.

**Gate G2:** E0–E3 findings and limitations documented; exact baseline or quantified discrepancy; eligible population and consistent metrics; trusted scripts/tests; permission to continue within approved scope. If some experiments are limited to Level A, mark them as such and only combine metrics that can be compared credibly.

## 7. Phase 3 — Combined optimization, holdout and robustness

**Goal:** Choose a small set of defensible configurations; not merely the lowest historical mean cost.

| Task ID | Work | Expected output |
|---|---|---|
| P3.01 | Confirm grid, fixed eligible universe, chronological split and decision protocol before optimization | 48 primary configs + exact baseline if necessary; resource estimates; locked metrics; risk guardrails / thresholds |
| P3.02 (E4) | Run primary combinations on development data using shared cache and independent policy states; if needed screen with documented rationale | Config-level metrics + paired tables, interaction analysis, reproducible run manifest |
| P3.03 | Rank only feasible alternatives via Pareto trade-offs (cost, tracking, completion, tail behavior); select 1–2 candidates or no-change | Baseline vs short list, rationale, exclusions and uncertainty |
| P3.04 (E5) | Lock selections and run chronological holdout once for evaluation; do not retune on holdout | Holdout paired deltas, coverage, confidence intervals if supported, completion and tail risk |
| P3.05 | Stress by spread, tick bps, liquidity, trading frequency, volatility, duration, participation, side and session; sensitivity to fill/latency assumptions | Segment and sensitivity results, known weak regimes |
| P3.06 | Verify special-case compatibility separately if data/code support it: MaxVol, Sharpening, Limit, Amend/Reschedule, auctions | Compatibility evidence or explicit out-of-scope limitations |
| P3.07 | Independent review of methodology and claims (optional separate read-only agent/session), fix material findings | Review report and resolution, final candidate/decision |

Before viewing combined/holdout outcomes, agree business thresholds for acceptable completion, tracking/tail deterioration, coverage and other operational risks. Do not invent an approval threshold. If not yet approved, produce a descriptive development Pareto view if authorized, but do not declare a production recommendation or consume the holdout for selection. No silent scope expansions.

Use paired comparisons versus production baseline, equal-parent and volume-weighted views, trading-day clustered bootstrap where appropriate, sample counts and uncertainty. If only Level A evidence is available, replace the full-policy optimization with an explicitly limited opportunity/eligibility comparison; do not make a false 48-policy cost ranking.

**Gate G3:** selection rules and candidate choices locked before holdout; paired metrics, uncertainty and limitations documented; business guardrails reviewed; verified results support the recommendation or no-change. Never redefine pass criteria after seeing holdout outcomes.

## 8. Phase 4 — Final report and stakeholder presentation

**Goal:** Convert technical findings into a concise and credible decision story. Do not overload the main presentation with formulae or all 48 configurations.

| Task ID | Work | Expected output |
|---|---|---|
| P4.01 | Generate final charts from validated tables/scripts; no fake numbers | PNG / SVG where approved, corresponding plotted CSV, source/config metadata |
| P4.02 | Write standalone HTML research report | Executive conclusion, supporting experiments, data/coverage, baseline, risks, limitations, appendix |
| P4.03 | Produce 6–8 slide outline or company-approved presentation artifact | Clear one-message-per-slide titles and simple visual evidence |
| P4.04 | Check all headline claims against tables, exact baseline and holdout; validate reproducibility and deliverables | Final review, links/paths, commands and recommendation / next action |
| P4.05 | Close project task tracker and document unresolved or future work | Final PROGRESS with DONE/BLOCKED status as appropriate; no claim of unperformed work |

Recommended main presentation:
1. Why change? Actual Reference/Min/Actual progress trace, Catch-up episodes and motivation.
2. Trigger: frequency per order vs episode quantity and tail; explain the trade-off.
3. Target: repeat-trigger probability vs Take quantity/lag; explain hysteresis.
4. Price Cap: eligibility and cost/deferral by cap and spread/tick; retain unsuccessful cases.
5. Combined: Pareto cost vs lag, visibly flag infeasible completion/risk.
6. Robustness: holdout and selected subgroup paired deltas, confidence intervals and N.
7. Recommendation: Baseline vs one or two feasible candidates, cost, tracking, completion and limitations.
8. Optional appendix: methodology, simulator assumptions, QA, special scenarios and sensitivity.

Each chart must show units, baseline, sample/date coverage, observed or modelled status and a direct takeaway supported by evidence. Prefer common scales, paired bars/points, single message, restrained colors, no misleading dual axes. If cost is not identifiable, show opportunity metrics and label the limitation.

**Gate G4:** all outputs open, headline numbers trace to exact data/config, limitations and partial scope are clear, report does not claim unsupported production changes or measured impact. A decision to retain baseline is a valid finished outcome.

## 9. Execution autonomy and resume protocol

The research owner requests continuous execution across phases. The agent should not repeatedly ask permission for routine read-only analysis, coding, tests, checkpointing or already-approved bounded retrieval. After G0 evidence reconciliation, begin P1 and then P2, P3 and P4 in sequence as their gates pass.

Pause or narrow only when a meaningful blocker requires a decision: unapproved large retrieval/cost, missing required internal access, unclear baseline affecting validity, unavailable evidence for the requested claim, business risk thresholds requiring agreement, or a proposed production action. Continue independent safe tasks where possible and record what is blocked. Never bypass organization access or approval policies.

At the beginning of every session:
1. Read repo instructions, canonical MASTER_PLAN and PROGRESS; inspect actual artifacts, cache manifest and tests.
2. Reconcile last checkpoint; if task marked DONE, re-use its outputs rather than repeating it. If evidence is stale or contradictory, mark VERIFY and repair only the necessary part.
3. Pick the next unblocked task in dependency order, state expected output, implement and run checks.
4. Update PROGRESS (state, evidence, issues and exact next action).
5. Advance through completed gates; do not stop merely because a phase has a name. If runtime/context ends, leave a precise handoff.

At each phase close: report completed task IDs, evidence paths, validation, gate status (PASS / BLOCKED / REDUCED_SCOPE), unresolved issues and next task. Preserve existing files and don't restart all discovery because a new context/session began.

## 10. Copy-paste continuation command (send to the existing Coding Agent)

```text
Continue the existing VWAP Catch-up Optimization Research project.

Read the existing repository instructions, Phase 0 deliverables, current code,
data adapters, and prior progress. The research owner reports that Phase 0
has already been performed. Do not restart discovery or overwrite validated
artifacts. Reconcile actual evidence against Phase 0 tasks in the supplied
VWAP_Catchup_Master_Plan.md.

Install or merge the supplied plan as MASTER_PLAN.md (or use the existing
equivalent canonical plan), and create or update one persistent PROGRESS.md.
Map the existing Phase 0 artifacts to the task IDs, mark DONE only when their
exit criteria are supported, and resolve only material gaps. Record exact
evidence paths, approved data scope and the next task.

Then execute Phase 1, Phase 2, Phase 3, and Phase 4 in sequence, following
the task IDs, dependencies, experimental protocol, evidence ladder, and
exit gates in MASTER_PLAN.md. Proceed automatically through routine,
authorized work where the gates pass. Reuse the existing tick-data
retrieval project and cached partitions; do not repeatedly retrieve
market ticks or build unnecessary infrastructure. Begin with the small
Phase 1 pilot and validate data quality before expanding the dataset.
Use one main research agent; an independent read-only reviewer is optional
when there is a concrete validation need.

Do not ask me to re-confirm every phase. Pause only for material decisions:
unapproved large data pulls or resource use, missing permissions, unresolved
production semantics that affect validity, insufficient evidence for the
intended analysis, business guardrails requiring my decision, or any
production modification. Continue safe unblocked tasks and record blockers.
Never fabricate data, fills, costs, or a favorable result.

After each meaningful task and before ending a session, update PROGRESS.md
with the task state, evidence, commands/tests, decisions, remaining issues,
and the exact next action. New sessions must read MASTER_PLAN.md,
PROGRESS.md and relevant existing artifacts, then resume from the last
validated checkpoint instead of repeating completed work.

The final deliverables are reproducible experimental results, simple
decision-oriented charts, a standalone HTML report and a 6–8-slide
stakeholder presentation outline. Support any recommended change with
matched baseline comparisons, completion/tracking guardrails, holdout and
clear evidence limits. If the data cannot support counterfactual cost or
if no candidate passes, present the more limited conclusion honestly.

Start now by reconciling the completed Phase 0 evidence, installing the
persistent plan and tracker, and identifying and implementing the first
unblocked Phase 1 task. Do not merely return another planning document.
```

## 11. Short command for future sessions

```text
Read MASTER_PLAN.md, PROGRESS.md and the relevant existing outputs.
Continue from the next unblocked task in the current phase. Run and
validate the work, update the tracker with evidence and the exact next
action, and advance to the next phase when its gate passes. Do not repeat
validated tasks or exceed approved access/resource scope.
```

This is an execution plan, not a report of actual experimental completion. The company workspace, Phase 0 outputs, approved budgets and production baseline were not directly inspected here. The agent must verify them in the existing project; all Phase 1–4 tasks remain unverified until local evidence exists.
