# VWAP / MAGI — PowerPoint Copilot Incremental Update Prompt

## Objective

Update the existing Model Risk Review presentation. This prompt supersedes the economic payoff assumptions and final conclusion wording in the earlier prompt. Make only the following changes:

1. Update the existing economic rationale / executive summary slide to use the revised illustrative calculation.
2. Replace the final Key Takeaways slide with the four conclusions below.
3. Add the concise technical derivation to the Speaker Notes of the economic rationale slide (or the final Key Takeaways slide if there is no separate economic rationale slide).

Preserve all existing empirical analysis, charts, figures, slide order and corporate formatting. Do not add a separate slide if the relevant content already exists. Do not discuss threshold optimization or propose a new cutoff; this review evaluates the existing model and its use.

## 1. Update the economic rationale slide

### Economic Relevance Beyond Absolute Accuracy

Use the following market-microstructure-based illustrative scenario:

| Parameter | Illustrative assumption |
|---|---:|
| Representative quoted bid-ask spread | 8 bps |
| Half-spread reference | 4 bps |
| Parent-order quantity whose timing is adjusted | 10% |
| Conditional parent-order improvement if correct | +0.40 bps |
| Conditional parent-order deterioration if incorrect | −0.30 bps |
| Theoretical break-even directional accuracy | 42.9% |
| Illustrative expected improvement at 50.34% accuracy | +0.0524 bps (approximately +0.05 bps) |

Keep the slide concise. Highlight the 42.9% break-even accuracy and approximately +0.05 bps illustrative expected benefit. Label the example clearly as theoretical, conditional on non-neutral realized outcomes and before additional execution costs.

The 8 bps spread is a representative scenario assumption, not a verified current TSE-wide average. The 10% adjusted quantity and asymmetric downside are hypothetical, not empirical estimates. Do not confuse the 10% quantity assumption with the observed 15.05% directional signal frequency (a percentage of prediction records).

## 2. Replace the final Key Takeaways slide

**Title: Key Takeaways**

**Subtitle: Predictive capability, economic relevance and performance stability**

### 1 — Modest but Consistent Predictive Edge

Absolute directional accuracy remains around 50%, with positive lift over the matched random benchmark across all evaluated universes and both evaluation windows (+6.23 pp over 6 months and +7.34 pp over 3 months overall).

### 2 — Economic Relevance Beyond Absolute Accuracy

Directional accuracy alone does not determine economic value. Under illustrative asymmetric payoff assumptions, the theoretical break-even accuracy is 42.9%, demonstrating how moderate predictive accuracy could contribute positively to VWAP execution performance.

### 3 — Selective and Controlled Execution Adjustment

With a directional signal frequency of approximately 15%, the model serves as a complementary execution timing signal, providing limited speed adjustments while preserving the core VWAP execution strategy.

### 4 — Overall Stability with Market Regime Sensitivity

Aggregate predictive performance remains broadly stable. The November weakness in TOPIX500 coincided with a significant technology-sector sell-off, particularly in semiconductor stocks, and is consistent with sensitivity to adverse market conditions rather than necessarily indicating structural model deterioration.

Treat the November sell-off explanation as a plausible interpretation, not an established causal attribution. Retain the observed November deterioration in the underlying analysis; do not claim that it falls within formal performance tolerances unless those tolerances have been independently established.

**Overall Conclusion (if space permits):**

The evaluation indicates that the model retains a modest but consistent predictive edge, with potential economic relevance and a controlled role as an incremental execution timing signal within the VWAP framework.

**Slide footnote:**

Absolute accuracy and benchmark-relative lift use different treatments of neutral outcomes. Economic estimates are illustrative and do not represent realized execution improvements.

## 3. Speaker Notes — Estimation of Economic Break-even Accuracy

Insert the following English text in Speaker Notes, not as a large paragraph in the slide body:

The theoretical break-even accuracy is estimated using a simplified market microstructure-based payoff framework.

Assuming a representative bid-ask spread of 8 bps and an execution timing adjustment affecting 10% of the parent order quantity, a correct prediction with an assumed timing benefit equivalent to half the spread would result in a marginal execution improvement of 0.4 bps (4 bps × 10%).

For illustration, assume the downside of an incorrect prediction is 0.3 bps, or 75% of the correct-signal benefit. This is a hypothetical asymmetric payoff scenario; the model's limited adjustments do not by themselves establish such asymmetry.

Break-even Accuracy = Expected Loss / (Expected Benefit + Expected Loss)

= 0.3 / (0.4 + 0.3) = 42.86%, or approximately 42.9%.

At the observed six-month conditional directional accuracy of 50.34%:

Expected Incremental Value = 0.5034 × 0.4 − 0.4966 × 0.3 = +0.05238 bps, or approximately +0.05 bps.

At the observed three-month conditional directional accuracy of 50.44%, the same illustrative assumptions imply +0.05308 bps.

These calculations demonstrate how directional accuracy and the asymmetry of execution payoffs jointly determine potential economic value. They are conditional on non-neutral realized outcomes and exclude additional execution costs. The assumptions are not measured model payoffs, and the result should not be interpreted as realized VWAP improvement or a book-wide performance estimate.

## 4. Presentation requirements

- Use formal, concise English suitable for an internal Model Risk Management review.
- Retain the existing corporate layout, typography and design; use four numbered rows for the final Key Takeaways slide if feasible.
- Keep the technical derivation in Speaker Notes and the main slide visually concise.
- Distinguish hypothetical economic values from historical model evaluation results.
- Do not introduce comments about threshold selection, optimization or changes.
- Do not modify unrelated slides, calculations, or empirical findings.
- Check that the updated 0.40 / 0.30 bps payoff assumptions, 42.9% break-even figure and approximately +0.05 bps expected value are consistent wherever the illustrative example appears.
