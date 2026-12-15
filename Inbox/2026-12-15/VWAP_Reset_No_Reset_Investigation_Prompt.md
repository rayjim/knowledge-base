# VWAP Reset / No Reset — Evidence-Based Code Investigation

## 1. Role and objective

Act as a senior equity execution algorithm engineer and code investigator. Investigate the existing VWAP Reset / No Reset, rescheduling, progress memory and sharpening implementation in this repository. Produce a reliable, evidence-based technical report and a practical improvement proposal. This is an investigation, NOT an implementation task.

## 2. Mandatory constraints

- READ ONLY. Do not edit source code, tests, configuration, documentation or tracked files. Do not create patches, commits or branches. Return the report in your response. Do not run trading services, deploy, access production systems or transmit repository contents externally.
- Use read-only repository search and file inspection. Do not install dependencies or run commands with side effects. Existing test source may be inspected; do not execute tests unless separately authorized.
- Do not assume that the terminology or candidate designs below match the implementation. Verify them independently.
- Every material implementation claim must cite repository-relative file path, line range, and class/function or configuration symbol. Include short relevant code excerpts or pseudocode where useful.
- Distinguish VERIFIED (direct code evidence), INFERRED (reasoned from evidence), PROPOSED (new design), and UNKNOWN (not established). A comment or test expectation is not proof of runtime behavior.
- Trace callers, callees, conditions, configuration defaults and overrides. Check alternative paths before claiming behavior is universal. Do not invent missing code or business requirements.
- Work sequentially through the phases below. Keep a compact evidence ledger and a list of unresolved questions. If context is limited, finish one phase at a time and report the checkpoint; do not skip evidence collection to produce a polished conclusion.

## 3. Business context — hypotheses to verify

The VWAP algo is understood to use a Reference Curve, Min Band and Max Band. Actual execution below Min triggers catch-up. Current catch-up is understood to target Min; a proposed future change targets the midpoint between Min and Reference after triggering below Min. Normal posting uses available budget up to Max, with TSE and Dark allocation understood to be approximately 50:50 in relevant configurations. Sharpening is understood to adjust Min only, starting near actual execution and gradually recovering toward normal Min; Reference and Max are not sharpened. These are discussion inputs, not verified code facts.

The design goal is to avoid unnecessary resets and discontinuities without increasing execution risk or implementation complexity. Preserve existing posting architecture unless evidence shows a material issue. Prefer a unified sharpening function over arbitrary small/large-behind branches, if safe. Do not conflate Reset, Resize, Recalculate and Reschedule; establish their actual meanings first.

## 4. Phase 1 — Repository discovery and terminology

Locate relevant modules using search terms such as VWAP, NoReset, Reset, Reschedule, Resize, Sharpen, CatchUp, MinBand, MaxBand, Reference, LimitAway, MaxVol, IWould, PassiveVWAP, Pause, Resume, DPM, SLS, StopHL, BestOwn, IST and MixAhead. Search spelling variants and follow actual symbols. Identify entry points, state holders, scheduler, execution policy, configuration, tests and market-specific overrides. Record branch/version if visible. Produce a component map and call graph. Define each term from code, including whether reset changes benchmark, operational schedule, deviation state or other state.

## 5. Phase 2 — Reconstruct schedule and execution mathematics

Trace how parent quantity, cumulative executed quantity, time window, historical/forecast volume curve and parameters generate Reference, Min and Max. Establish units (shares, parent percentage, normalized remaining quantity), rounding, anchors, time basis and end-of-order convergence. Identify all reference-like quantities and distinguish reporting benchmark from operational control schedule if applicable.

Trace catch-up trigger, target, quantity, persistence after crossing Min, stopping conditions and interaction with limit price, spread cap, MaxVol, risk checks and outstanding orders. Determine whether the future midpoint behavior already exists behind a feature flag or is only a proposal. Trace TSE/Dark posting budget, allocation, pending cancel/new orders, fills, MixAhead and any independent caps. Establish whether Max is a hard aggregate execution budget or a posting target with exceptions. Provide exact formulas or code-derived pseudocode.

## 6. Phase 3 — Reconstruct the current Reset / No Reset matrix

Find all event handlers that can reset, resize, reschedule or recalculate. Trace NoReset enabled AND disabled. For each event, identify trigger, guards, timing/debounce, state before/after, schedule anchors, preserved quantities, sharpening behavior, posting behavior and relevant tests.

Cover quantity increase/decrease; limit amend; start/end amend; MaxVol amend; urgency/schedule parameter amend (including PmClose/Am% if present); NoReset/DPM change; IWould and Dark fills; IWould on/off; PassiveVWAP release; LimitAway entry/exit; SLS; StopHL/BestOwn/IST; pause/resume; manual fills/reschedule; and any other discovered events. Do not assume these names exist.

Build an AS-IS matrix with rows for events and columns for NoReset flag, large ahead (above Max), small ahead (Ref–Max), small behind (Min–Ref), large behind (below Min). State exact boundary inclusivity and any duration criteria from code. Each cell should identify reset/memory/no-reschedule/conditional/unknown, with evidence IDs. Separate actual behavior from proposed policy. Identify hidden exceptions and duplicated logic.

## 7. Phase 4 — LimitAway and progress memory

Trace LimitAway definition, entry/exit conditions, timer, natural price recovery versus customer limit amendment, whether partial fills can occur, and whether schedule progression continues during the event. Check repeated or overlapping events, pause, quantity/time changes, session breaks and near-end behavior.

Compare three candidates without presuming one is best:

A. Full memory: retain original schedule deviation.
B. Full reset: reanchor remaining schedule at actual execution.
C. Pre-event/partial memory: retain deviation present before the constraint, discount deviation accrued during the constraint.

Use signed deviation D = Reference - Actual (positive behind, negative ahead). For unchanged quantity and schedule, candidate retained deviation at exit = D_entry + w * (D_exit - D_entry), where w is between 0 and 1. This is an illustrative hypothesis, not production logic. Example: entry Ref 25%, Actual 20%; exit Ref 50%, Actual 20%; full memory retains 30 percentage points, pre-event memory retains 5, full reset retains zero. A partial memory control reference must be rebuilt to reach total quantity at End Time; do not permanently subtract the gap. Investigate whether the code already supports this through schedule anchors or other state. Address ahead, partial fills, changed quantity, repeated events and feasibility. Explain if partial memory is too complex or changes intended client semantics. Distinguish unavailable volume from merely unfilled volume; do not claim all LimitAway volume is unexecutable without evidence.

## 8. Phase 5 — Sharpening implementation and lifecycle

Locate exact formula, initial anchor, target, duration, clock, interpolation, rounding, start/stop/restart conditions and persistence. Verify which curves are affected. Determine whether normal Min moves during recovery and whether actual fills change the anchor. Trace repeated reschedule, overlapping events, pause/resume, session break and end-time behavior. Check whether sharpening can lower Min unnecessarily when Actual is above Min or indefinitely postpone mandatory catch-up.

Evaluate unified sharpening as a candidate: for event time t0, initial gap G = max(0, NormalMin(t0) - Actual(t0)); progress p = clamp((t-t0)/H, 0, 1); EffectiveMin(t) = NormalMin(t) - G*(1-p). This illustrative linear offset is not an assertion about existing code. Check invariants, monotonicity, zero-gap behavior, lot rounding, time remaining and repeated events. Compare with existing formula before proposing changes. For small gaps, adjustment naturally becomes small; for zero gap it vanishes. Assess whether a separate small/large threshold adds real value. Fixed duration does not guarantee safe absolute take rate for large orders; examine existing controls. Prefer existing duration in Phase 1 unless evidence justifies dynamic duration. Avoid resetting timer on routine recalculation or every fill.

## 9. Phase 6 — Future midpoint catch-up compatibility

Investigate whether Min is both trigger and target today. Proposed future behavior: trigger when Actual < EffectiveMin; target = (EffectiveMin + Reference)/2. Determine if catch-up is latched until target reached, or recalculated/stopped on crossing Min. This distinction matters.

Test the mathematical counterexample: Ref 40%, NormalMin 33%, Actual 20%, EffectiveMin 21%. Old target implies 1 percentage point demand; naive midpoint implies 10.5 points. Small gap example: Actual 32%, EffectiveMin 32.1%, Ref 40% gives 0.1 vs 4.05 points. These are requested quantities, not guaranteed immediate fills. Check actual caps and execution feedback.

Compare: (1) existing Min-only sharpening with unchanged catch-up, (2) Min-only target during recovery then midpoint (possible transition jump), (3) shared sharpening progress for midpoint weight, Target = EffectiveMin + 0.5*p*(Reference-EffectiveMin), (4) directly smooth target or cap incremental demand. Check zero-gap behavior: blindly ramping midpoint weight on a zero-gap event may unnecessarily suppress normal execution. Assess continuity at start/end, trigger crossing, repeated events, normal curve movement, and state requirements. Recommend the simplest compatible approach supported by code. If midpoint is not implemented, keep current-state findings separate from future design.

## 10. Phase 7 — Posting and risk interaction

Verify that normal posting during sharpening uses the existing Max-based plan and allocation. Trace whether catch-up demand reserves budget before posting; include executed, live, pending and cancel-pending quantities, concurrent TSE/Dark fills and any IWould exceptions. Assess overshoot, double allocation, signaling, max participation and order-size controls. Do not recommend separate posting sharpening without a concrete failure mode. Distinguish passive liquidity opportunity from immediate aggressive execution risk. Verify client limit and hard risk controls remain effective under every candidate.

## 11. Phase 8 — Scenario walkthrough and validation plan

Use code-derived calculations, not invented production results. For each scenario report before/after Reference, Min, EffectiveMin, Max, Actual, signed deviation, catch-up target/demand, posting budget, timer state and applicable risk checks. If values cannot be determined, say why.

- Small behind, large behind, zero gap, small ahead, large ahead.
- LimitAway short/long, natural recovery, limit amend, partial fills, repeated/overlapping events.
- Quantity increase/decrease including near-completed orders; end extension/shortening; pause/resume.
- IWould/Dark fill above Max; repeated reschedule during sharpening; session boundary; close proximity; insufficient liquidity and MaxVol binding.
- Current versus future midpoint behavior; zero duration, zero remaining quantity, rounding/lot-size boundaries, NoReset on/off.

Propose unit/integration/replay tests without modifying or executing them. Include invariants: no unauthorized price/quantity, no double-counting outstanding, valid band ordering where required, no unexpected reference/target jumps, no indefinite sharpening, no regression in normal posting. Completion is a goal subject to client/risk constraints, not a guarantee. Suggest historical replay metrics: schedule jumps, requested and actual take in 1/5/30 seconds, participation, markout, VWAP deviation, completion and venue allocation. Separate testable predictions from measured results.

## 12. Phase 9 — Improvement proposal and final report

Compare at least the baseline (no change), minimal reuse of existing memory/sharpening, and any justified alternative such as partial memory. For each provide evidence, business semantics, affected symbols, state changes, complexity, risks, compatibility, tests and rollback/feature flag considerations. Do not produce patches. Prefer minimal changes and avoid new thresholds, timers or curves unless justified. Do not assume all resets should be removed: identify legitimate business reasons and distinguish explicit client intent from automatic events. Evaluate whether large-ahead reset could replenish posting budget and create a feedback loop; establish actual code behavior first.

Return one Markdown technical report with these sections:

1. Executive summary — verified findings, top risks, recommended next step.
2. Scope and evidence coverage — inspected modules, version, limitations.
3. AS-IS architecture and terminology — call graph, formulas, state.
4. AS-IS event decision matrix — with evidence IDs.
5. LimitAway findings and memory alternatives.
6. Sharpening findings and lifecycle.
7. Midpoint compatibility and posting/risk interactions.
8. Scenario walkthroughs and identified defects/risks (distinguish proven defects from hypotheses).
9. TO-BE decision matrix and ranked alternatives — clearly mark proposals.
10. Recommended Phase 1 minimal design and optional Phase 2 — conceptual pseudocode, affected components, dependencies, acceptance criteria; no implementation.
11. Test/replay plan.
12. Open questions for business/IT and blockers.
13. Evidence ledger: ID | path:line range | symbol | observed behavior | confidence/status.

For each recommendation state why, evidence supporting it, counterarguments, assumptions and what would falsify it. If evidence is insufficient, recommend further investigation rather than a confident change. End with a concise GO / CONDITIONAL GO / NO GO assessment for each proposed change (design readiness only, not deployment approval). Confirm whether any files were modified; expected answer: none.

Start with Phase 1 now. Do not jump directly to the proposed design. If the repository cannot be fully inspected in one context window, return the completed phases and an exact continuation checklist with evidence IDs and unresolved symbols.
