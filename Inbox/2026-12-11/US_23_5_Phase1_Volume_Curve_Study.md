# Phase 1 — US 23/5 Trading: Japanese Equity Intraday Volume Curve

**Code Agent Prompt | Research as of 2026-12-11 (JST)**

## 1. Objective

Act as a quantitative equity market microstructure researcher. Implement a small, reproducible exploratory study using our existing Japanese equity one-minute market volume data. Investigate whether the launch of US exchange overnight trading is associated with an early change in intraday volume distribution for Japanese equities with high US technology exposure.

Do not build a production model, perform a full causal study, or investigate internal client flow, execution TCA, price prediction or US market data in this phase. Focus on volume only. The results may be positive, negative, mixed or inconclusive.

## 2. Event and sample periods

US exchange overnight trading began on December 6, 2026 at 21:00 ET, corresponding to December 7 at 11:00 JST. US overnight trading previously existed on ATSs; this is an expansion of exchange access, not the first availability of overnight trading.

| Sample | Dates (inclusive, JST) | Purpose |
|---|---|---|
| Primary pre-event | 2026-11-30 to 2026-12-03 | Four matched weekdays, Mon–Thu |
| Primary post-event | 2026-12-07 to 2026-12-10 | Four complete post-event days, Mon–Thu |
| Historical robustness baseline | 2026-11-09 to 2026-12-04 | Use actual TSE trading days; compare matched weekdays where possible |

Exclude December 11 from this initial run: it is incomplete as of the research cutoff and is the December quarterly SQ date. Flag other SQ, index rebalances, earnings, corporate actions, halts and unusual stock-specific events if identifiable. Do not silently exclude observations. December 4 may be included in the longer historical baseline but not the primary matched comparison.

Official event source: https://www.nasdaq.com/press-release/us-stock-trading-now-runs-23-hours-day-five-days-week-2026-12-07

## 3. Stock universe (fixed before examining post-event results)

Start with a deliberately small, qualitative proxy for high US technology exposure:

| TSE code | Company |
|---|---|
| 6857 | Advantest |
| 8035 | Tokyo Electron |
| 6146 | Disco |
| 6920 | Lasertec |
| 5803 | Fujikura |
| 9984 | SoftBank Group |

Report both the group and each stock individually. These are candidate exposure names, not statistically estimated US betas.

For comparison, use a broad fixed TSE Prime stock universe if readily available, and a small domestic-oriented comparison basket: 9020 (JR East), 9022 (JR Central), 9531 (Tokyo Gas), 9532 (Osaka Gas), 2269 (Meiji Holdings), 2802 (Ajinomoto). Verify identifiers and data coverage. These are imperfect controls, not unexposed stocks. If readily available, add a comparison matched on pre-event ADV and market cap; do not expand scope if difficult. Freeze all membership and weights using pre-event information only.

## 4. Data discovery and validation

Inspect the existing repository, data-access utilities, schemas and conventions first. Reuse existing data loaders and configuration. Required fields: trading date, stock code, minute timestamp, market traded volume. Optional: traded value, auction flags, market cap and historical ADV.

- Use JST and the actual TSE trading calendar. Verify minute start/end labeling and whether volume is incremental or cumulative. Convert cumulative volume if required.
- Verify venue coverage and units; use a consistent market-volume definition, preferably TSE on-book volume. Do not confuse internal execution volume with total market volume.
- TSE sessions: 09:00–11:30 and 12:30–15:30; closing auction execution at 15:30 after the 15:25–15:30 pre-close period. Do not treat lunch or the closing auction waiting period as missing continuous trading.
- Identify opening, AM closing, PM reopening and final closing auction prints separately where possible. If minute bars mix auction and continuous prints, document it; do not invent a split.
- Distinguish missing data from genuine zero volume. Validate daily totals, duplicates, stock/date completeness and abnormal days. Use a consistent balanced panel for primary charts; disclose excluded stock-days and reasons.
- Do not modify production code, expose credentials, export restricted raw data, or commit confidential data or outputs to GitHub. Keep generated local outputs subject to company policy.

## 5. Core calculations

For stock i, day d, minute t:

- Minute volume share: `share[i,d,t] = volume[i,d,t] / total_daily_volume[i,d]`.
- Cumulative volume curve: `cum_share[i,d,t] = sum(share[i,d,s] for s <= t)`.
- Normalized absolute volume: `norm_volume[i,d,t] = volume[i,d,t] / ADV_pre[i]`, where ADV_pre is mean daily share volume over the historical pre-event baseline, fixed across both periods.
- Compute each stock-day curve first, then average across days and stocks with equal stock weights. Report pre and post curves, and post minus pre differences in percentage points. A pre-event turnover-weighted group curve is optional.
- Report total daily volume / ADV_pre as well as share metrics: relative volume redistribution is not necessarily an increase in absolute volume.
- Use five-minute aggregation for readable charts; retain one-minute detail around 11:00. Do not smooth across lunch or auctions. Daily normalization is retrospective, not a live prediction feature.

## 6. Three analyses only

### A. Full-day intraday volume curve

Compare pre/post minute or five-minute volume share and cumulative volume share for high-exposure stocks, comparison stocks and (if available) the broad market. Show the difference curve. Look for redistribution from morning to afternoon, changes near 11:00 and 12:30, and closing auction changes.

### B. US session opening event (11:00 JST)

Plot one-minute volume share and normalized absolute volume from 10:30 to 11:30. Compare pre/post and high/low exposure groups. Calculate abnormal volume relative to the same stock and clock minute in the historical baseline (use ratios of aggregated sums for windows to avoid unstable minute-level zero denominators). Report 10:45–11:00, 11:00–11:05, 11:05–11:15 and 11:15–11:30 separately. Note that US opening and proximity to TSE AM close overlap; use same-clock pre-event comparisons. Assign auction trades separately where possible.

### C. Time-bucket summary and simple exposure contrast

Use mutually exclusive buckets (start inclusive, end exclusive), with boundary auction executions assigned explicitly according to the feed convention:

| Window JST | Interpretation |
|---|---|
| 09:00–10:45 | Early morning |
| 10:45–11:00 | Before US open |
| 11:00–11:05 | Immediate US open |
| 11:05–11:15 | Early reaction |
| 11:15–11:30 | Late AM continuous trading |
| AM closing auction | Separate if identifiable |
| 12:30–12:35 | PM reopening, including auction if not separately identifiable |
| 12:35–13:00 | Early PM |
| 13:00–15:25 | Remaining continuous trading |
| Closing auction | Final closing print |

Ensure buckets reconcile to daily volume; include any unmatched boundary prints explicitly. Also report aggregate AM share, PM share and closing auction share, defining whether PM includes closing auction.

For every bucket report pre/post share (%), change (percentage points), pre/post normalized absolute volume and sample sizes. Calculate a descriptive difference-in-differences contrast: `(high_post - high_pre) - (comparison_post - comparison_pre)`. Do not interpret this as a causal estimate. Show stock-level changes and daily results for all four post-event days; test whether the direction survives leaving out each post-event date and using the longer baseline.

## 7. Deliverables

Produce a concise Markdown report and local chart files, with reproducible code (Python or existing repository language). Suggested local output directory: `research/us_23_5_phase1/` (adapt to repository conventions).

1. Full-day five-minute volume-share curves (pre/post) and cumulative curve difference, by group.
2. 11:00 event plot (one-minute resolution), with high-exposure and comparison groups, pre/post and normalized absolute volume.
3. Time-bucket summary table and stock-by-bucket change heatmap (centered at zero).
4. Daily consistency table, including daily total volume / ADV and key bucket changes.
5. Data-quality summary, exact sample dates, formulas, universe, limitations and reproducible run command.

Save aggregate tables as CSV and figures as PNG or SVG if permitted locally. Keep the report short: executive summary, methodology, results, limitations, next steps. Explicitly report if there is no detectable pattern. No synthetic data or fabricated results.

## 8. Interpretation and stopping criteria

Answer these questions:

- Is there a new volume concentration around 11:00 JST?
- Is volume redistributed from AM to PM, particularly around 12:30?
- Are changes larger in the high-exposure basket than in comparison stocks?
- Are changes broad across stocks and dates, or driven by one name or one day?
- Is the effect visible in both volume share and normalized absolute volume?
- Is cumulative volume curve drift large enough to justify monitoring existing VWAP schedules?

There are only four post-event trading days. Stock-minute rows are not independent observations; avoid conventional minute-level significance claims. December seasonality, market news, SQ-related positioning, and sector shocks may confound results. Treat the analysis as an early signal check, not proof of causality or a reason to change production parameters. Report effect sizes in percentage points and consistency rather than optimizing for significance.

Start by identifying usable datasets and reporting a brief implementation plan, then implement and run the study if data access permits. If a required field is unavailable, document the blocker and complete the feasible subset. Stop after this Phase 1 analysis; do not automatically proceed to other research phases.
