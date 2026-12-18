# VWAP / MAGI — PowerPoint Copilot Prompt

## Task

Based on the existing PowerPoint presentation, insert one executive summary slide at the beginning of the model evaluation section. Do not modify the existing slides.

**Slide title: Model Evaluation Rationale and Economic Relevance**

Explain why a 30-minute intraday price prediction model with absolute directional accuracy around 50% may still provide meaningful incremental value to a VWAP execution strategy.

## Slide content

### 1. Statistical Edge — Predictive Capability

- Absolute directional accuracy: 50.34% (six months) and 50.44% (three months).
- Accuracy lift over the output-mix-matched random benchmark: **+6.23 pp** (six months) and **+7.34 pp** (three months).
- Positive historical lift across all evaluated stock universes indicates predictive information beyond the matched random benchmark.
- Absolute directional accuracy excludes neutral realized outcomes; benchmark-relative lift includes them. These are different metrics and should not be directly subtracted or combined.

### 2. Economic Relevance — Accuracy Is Not Economic Utility

- Expected economic value depends on both directional accuracy and the magnitude of execution benefits and losses.
- Illustrative assumption: **+6 bps** when correct and **−5 bps** when incorrect, measured on the quantity whose execution timing is adjusted relative to the base strategy.
- Expected value = p × average benefit − (1 − p) × average loss.
- Under this simplified assumption, break-even accuracy = 5 / (6 + 5) = **45.45%**.
- At 50.34% accuracy, illustrative expected value is approximately +0.54 bps on the adjusted quantity, conditional on non-neutral outcomes and before additional execution costs.
- This is a theoretical example, not an empirical model performance result. Actual economic value depends on observed payoffs, neutral outcomes, costs, and execution dynamics.

### 3. Controlled Usage — Incremental Execution Adjustment

- MAGI is an auxiliary execution timing signal, not a standalone trading or investment decision model.
- UP/DOWN signals represent **15.05%** of all evaluated prediction records over six months.
- In the remaining 84.95% of records, the model emits a neutral signal and does not initiate a directional adjustment.
- Speed adjustments are limited by existing VWAP scheduling logic, execution progress, liquidity conditions and execution constraints.
- Signal frequency is a percentage of prediction records, not a percentage of executed order quantity.

## Key takeaway

**Directional accuracy measures predictive capability, but does not by itself determine economic utility.**

The model should be evaluated in the context of its statistical predictive capability, potential economic relevance and controlled role within the VWAP execution framework.

## Design instructions

- Create one concise executive summary slide only.
- Use a clean three-column layout: Statistical Edge / Economic Relevance / Controlled Usage.
- Emphasize +6.23 pp, +7.34 pp, 45.45%, and 15.05%.
- Clearly label the payoff example as illustrative and distinguish it from measured historical results.
- Keep supporting qualifications readable and close to their corresponding figures.
- Use concise, formal English appropriate for an internal Model Risk Management review.
- Match the existing presentation's corporate design, font, color palette and formatting.
- Do not introduce unsupported empirical performance claims or infer actual VWAP improvement from the illustrative calculation.

