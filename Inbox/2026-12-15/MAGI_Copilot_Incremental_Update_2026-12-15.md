# MAGI Model Risk Review — Incremental Excel Update Prompt

**Meeting date:** 15 December 2026  
**Purpose:** Update the existing Copilot-prepared questionnaire using the additional IT discussion. This is a second-pass update, not a new questionnaire.

## 1. Instructions to Copilot

Use the attached, already drafted Excel workbook as the source of truth for its structure and existing answers. Inspect both `HighPriority` and `MediumPriority` sheets. Match questions by item number **and actual question text**, because item numbers repeat. Prioritize HighPriority. Update only the relevant Answer cells; retain previously supported answers and do not overwrite more specific verified evidence with generic meeting notes. Preserve question text, formatting, formulas, sheet names and layout. Use the existing Follow-up field/section (including the final Follow-up row if that is how the workbook is structured) to consolidate unresolved matters. Do not add columns or sheets unless requested. If direct editing is unavailable, return a paste-ready table with sheet, question reference, revised answer and follow-up.

Write external-facing answers in concise professional English, normally 2–4 sentences. Separate confirmed current practice from proposed evidence, historical recollection, hypotheses and pending checks. Do not present planned analyses as completed, or imply Risk has accepted a reduced scope unless explicitly documented. Do not invent numeric results, configuration values, sign-off dates, review frequency, thresholds or owners. Where existing evidence conflicts with these notes, flag the discrepancy rather than silently resolving it. Use **Algo System**, never Augur/Auger. Preserve the distinction between model validation and business execution performance.

## 2. Additional meeting facts and answer updates

### HighPriority — Item 8 / Q8.1: Actual per-run validation, shuffle and overlapping samples

**Meeting update:** IT should provide one representative actual training/validation run with its configuration and a simple explanation of the training split, shuffle and overlapping-label treatment. A test configuration may be available, but it must not be confused with production configuration. A production inference process does not itself have a test period; historical training/validation/test periods must be linked to the deployed model where possible.

**Draft answer (use until evidence is added):**
> The training and validation setup will be illustrated using a representative model training run, including the data periods, split method, shuffling and treatment of overlapping prediction-label windows. The corresponding configuration and run details are being retrieved.

**Follow-up:** Obtain a dated actual run, training/validation/test date ranges, split granularity, shuffle order, overlap treatment and any gap/purge safeguards. Confirm whether the run is representative of the current model. Do not claim that multiple runs or safeguards were performed without evidence. If a test-only configuration is provided, label it accordingly.

### HighPriority — Item 12: Realized outcomes and full three-class confusion matrices

**Meeting update:** Existing daily monitoring and an existing evaluation tool were discussed. The tool can calculate historical performance if the necessary retained data are available. IT will search for existing results and estimate the effort of producing the requested 2025–2026 coverage. A recent one-month period is the preferred initial evidence if full coverage cannot be prepared this week; a recent week is an alternative if necessary. A one-day monitoring screenshot may supplement, but not substitute for, the aggregate evaluation. No counts, exact period or completed new analysis were supplied in the meeting.

**Draft answer:**
> Model performance is monitored on a daily basis using the existing evaluation framework. An existing evaluation tool is available to calculate realized prediction performance from retained data. We are checking the availability of the requested 2025–2026 results by horizon and cluster. If the full historical analysis cannot be prepared for the initial response, we propose providing a recent representative monitoring period first, with the remaining historical coverage as a follow-up.

**When evidence arrives:** Replace the provisional wording with the exact dates, model version, horizons/clusters and full 3×3 counts for each available group. Report UNKNOWN and unmatched/missing records separately; do not treat them as NEU. Attach an actual daily monitoring screenshot if available and describe what it shows. Clearly label partial coverage; do not claim that a week/month satisfies the full two-year request. Do not infer a formal weekly/monthly review schedule merely from discussion of occasional aggregate reviews.

### HighPriority — Item 14: Always STAY, random and persistence baselines

**Meeting update:** Prefer existing historical evaluation results rather than unnecessary re-computation, if suitable evidence exists. No actual baseline result was confirmed in this meeting.

**Draft answer:**
> We are reviewing existing backtest and evaluation results to confirm whether comparable baseline results are available. Any additional comparison required for the requested out-of-sample period will be identified as a follow-up.

**Follow-up:** Locate all three requested baselines: always STAY, random with the same class mix, and persistence using information available at prediction time. Confirm evaluation dates were not used for tuning, population/coverage, metric definitions and counts. Do not equate the existing evaluation framework with a completed baseline comparison.

### HighPriority — Item 17: Reliability table and multiclass Brier score; use of confidence

**Meeting update:** The team has historically used an existing model evaluation framework tailored to the execution use case, including precision and other directional-performance metrics. The transcript is unclear about the exact additional metric names; obtain the actual report and definitions instead of guessing. The requested calibration analyses are not established as existing reports. The published directional signal is an input to execution urgency, not an investment-position decision. Realized labels are reported retained; retention of original UP/NEU/DOWN probabilities remains unconfirmed.

**Draft answer:**
> The existing model evaluation framework focuses on directional prediction performance and its relevance to VWAP execution, including precision and other established performance metrics. MAGI provides a directional signal as an input to the Algo System rather than determining the client order quantity. We propose providing the existing evaluation results and are checking the availability of the underlying probability outputs required for the requested reliability table and multiclass Brier score.

**Follow-up:** Confirm exact existing metrics and definitions, whether users/Algo consume confidence as a probability or for child-order sizing, and availability of original three-class probabilities from the current model. If available, assess calibration on a defined evaluation period; if unavailable, document the limitation and assess feasibility of historical reconstruction. Do not compute a probability Brier score from the fixed 0.5 threshold or only hard labels. Existing directional metrics are complementary, not equivalent substitutes for calibration. Do not state that Risk waived calibration. A shorter recent performance report is interim evidence only.

### HighPriority — Item 19 (model version/configuration and approvals, not the separate confidence question)

**Meeting update:** IT should retrieve the actual production configuration relevant to the July–August 2026 sample and provide a short explanation. A historical training/test configuration is not necessarily the deployed configuration. The February 2024 EOS release and subsequent release/sign-off evidence remain to be located.

**Draft answer:**
> The production model version and configuration applicable to the July–August 2026 sample are being retrieved. These will be provided with a brief explanation and the available change and approval records since the February 2024 EOS go-live.

**Follow-up:** Retrieve version/configuration identifier, effective dates, deployment mapping to the sample and relevant settings; obtain EOS and subsequent release approval records. If a current configuration differs from the sample-period configuration, identify both. Preserve existing separately verified answers on confidence=0.5, blank fields and UNKNOWN filters; this meeting does not resolve the 729-record reconciliation.

### HighPriority — Item 11: Acceptance criteria and release sign-off

**Context retained from earlier discussion:** Acceptance is based on existing backtest performance; for EOS, comparison with the preceding production version with the objective of broadly comparable performance. The exact metrics, tolerances, approver and dates remain to be evidenced. Do not invent numerical limits or claim equivalence has been proven.

**Draft answer:**
> Model acceptance is assessed using the existing backtest evaluation framework. For the EOS release, the assessment was based on comparison with the preceding production version, with the objective of maintaining broadly comparable performance. The applicable historical evaluation and sign-off records are being retrieved.

**Follow-up:** Find release email/sign-off, actual comparison metrics and numbers, acceptance criteria (including whether any formal tolerance existed), approver/date and subsequent release records.

### HighPriority — Item 20: Signal frequency, monitoring and escalation

**Meeting update:** Daily monitoring was discussed. Existing monitoring output should be used as evidence. Periodic aggregate evaluation may be performed using the existing tool, but no fixed weekly/monthly cadence was confirmed. Current VWAP does not directly consume Close predictions. No cause for the reported CLUSTER01 Close frequency decrease (22.9% to 1.8%) was confirmed.

**Draft answer:**
> Model performance is monitored daily through the existing monitoring framework. The Close prediction signal is not directly used in the current VWAP execution strategy, so the reported decline does not directly affect that business use. We are reviewing the relevant monitoring results, the measurement basis for the reported frequency change and the applicable escalation process.

**Follow-up:** Provide actual monitoring screenshot/report, frequency denominator and observation dates/time-of-day, cause of decline, any lower limits and escalation triggers, owner and action history. Time-of-day composition is a hypothesis, not a confirmed explanation. Do not imply unused Close signals are exempt from model monitoring.

### Cross-cutting: Business context (only update if needed)

Retain the previously agreed concise business explanation: MAGI is an optional input to agency VWAP execution of TSE-listed equities, alongside spread, volatility and other available market inputs. It adjusts predefined execution urgency parameters; reference volume curve, client order direction and parent quantity are not determined by MAGI. Existing Algo-level controls apply. If no usable MAGI signal is available, standard Neutral VWAP logic applies. This is not a claim that execution can continue safely during loss of all market data. From 1 January to 30 November 2026, MAGI-selected orders accounted for about JPY 138 billion across 6,807 orders (0.81% of VWAP notional; 0.62% of order count). Low usage reflects the initiative to distinguish core Algo platform improvements from AI improvements. No proprietary investment exposure is generated by MAGI, but execution/operational risk remains. Do not use the limited exposure to dismiss explicit validation questions. Existing observed TCA results are descriptive, not a causal estimate of model benefit.

### MediumPriority handling

No new verified detailed technical findings were provided in this meeting. Preserve the existing answers and code-agent evidence. Reuse actual monitoring, training and evaluation evidence only where it directly answers a question. Do not mark confidence intervals, stress tests, regime analysis, cost-adjusted gain, incident/rollback tests or reconciliation as complete based on the meeting. Existing reporting metrics do not establish the requested pooled ratios or resolve the 2016 template issue. Do not introduce new answers based on ambiguous transcript fragments.

## 3. Consolidated Follow-up (internal working list)

Merge these items with the existing Follow-up section. Keep previously open items unless genuinely resolved. For each item include question reference, specific missing evidence, proposed responsible party (not a formal assignment), status and target date only if supplied. If the final Follow-up row is a single cell, use a concise numbered multiline list. Avoid duplicating lengthy answers in that row.

| Reference | Required evidence / action | Suggested route |
|---|---|---|
| Q8.1; Medium Q7/Q8.2 | One dated training run, configuration, split/shuffle, overlapping label windows, actual safeguards and point-in-time construction | IT / code agent |
| Item 19 (version/config) | July–August 2026 deployed version and configuration; deployment mapping and change history | IT |
| Item 11 / 19 | February 2024 EOS and later release sign-off; actual previous-version comparison criteria and results | IT / business archive |
| Item 12 | Find existing realized-outcome reports; check available data and estimate full 2025–2026 analysis; prefer recent one month as interim, one week if necessary; daily screenshot as supporting evidence | IT / evaluation tool |
| Item 14 | Existing three baselines and independent evaluation periods; new analysis if necessary | IT / business |
| Item 17 | Exact existing evaluation metric definitions; original probability retention; confidence consumption; reliability/Brier feasibility | IT / code agent |
| Item 20 | Daily monitoring evidence; actual frequency window, denominator, cause, thresholds, escalation and action history | IT |
| Prior open technical / governance items | Keep original unresolved items, including UNKNOWN reconciliation, formal owners, data quality/incident records and other explicit questions | Existing owners to be confirmed |

## 4. Optional internal IT confirmation message (Japanese; do not paste into English Answer cells)

今回のモデルリスク対応について、まず既存資料・既存ツールで確認できる範囲で、以下の情報をご共有いただけますでしょうか。

- **Item 8：** 実際の学習・検証Runを1例、学習・検証・テスト期間、データ分割方法、Shuffleのタイミング、予測対象期間が重複するサンプルの扱い（必要に応じてGap/Purgeの有無）と合わせて確認したいです。
- **Item 19：** 2026年7〜8月のサンプルを生成した本番モデルのVersion・Configurationを取得し、簡単な説明をお願いします。学習・テスト用設定とは区別してください。EOS以降の変更・承認履歴も既存資料があればお願いします。
- **Item 11：** 2024年2月EOSリリース時の新旧比較結果、実際の受入基準（数値基準があればその値）、承認メール・Sign-off記録を確認したいです。
- **Item 12：** 2025〜2026年の実績評価結果・Confusion Matrixが既存資料として残っているか確認をお願いします。全期間の集計が今週難しい場合、既存ツールで直近1か月程度（難しければ1週間程度）の集計が可能か、対象期間・Horizon・Clusterと作業見積りを教えてください。日次モニタリング画面のキャプチャも1例あると助かります。
- **Item 14：** Always STAY、同じクラス構成のRandom、Persistenceとの比較結果が既存のBacktest資料にあるか確認をお願いします。
- **Item 17：** 現行のモデル評価で実際に利用している指標（Precision等）の名称・定義と既存結果を確認したいです。また、UP/NEU/DOWNそれぞれの予測確率が保存されているか、Reliability Table及びMulticlass Brier Scoreの算出可否も教えてください。
- **Item 20：** 日次モニタリングの内容、シグナル発生率の集計条件、CLUSTER01 Closeの発生率低下の原因、アラート・エスカレーション基準及び対応履歴を、分かる範囲で確認いただけますでしょうか。

まずは既存資料を優先し、新規集計が必要なものは作業範囲と見積りを分けて整理したいと思います。よろしくお願いします。

## 5. Additional evidence input (append before running or in later passes)

```text
[ACTUAL DAILY MONITORING EVIDENCE]

[RECENT EVALUATION RESULTS: DATES / HORIZON / CLUSTER / COUNTS]

[EXISTING METRICS AND BASELINE REPORTS]

[ACTUAL TRAINING RUN AND CONFIGURATION]

[JULY–AUGUST 2026 PRODUCTION CONFIGURATION]

[RELEASE / APPROVAL / ACCEPTANCE EVIDENCE]

[PROBABILITY AVAILABILITY AND CALIBRATION FINDINGS]

[CONFIRMED FOLLOW-UP SCOPE / OWNERS / DATES]
```

## 6. Final output and quality checks

Return the updated workbook (or paste-ready updates if editing is unsupported), plus a short change summary identifying updated questions and the remaining Follow-up items. Verify that prior confirmed answers were preserved, no unsupported findings were introduced, and partial-period evidence is clearly labelled. Do not insert this entire prompt or the Japanese internal questions into the workbook Answer cells. The meeting transcript is noisy: the exact metric names and some item references were unclear. Use the actual questionnaire text and verified evidence to resolve them; otherwise keep them open.
