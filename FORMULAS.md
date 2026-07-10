# Model Formulas

This page documents the model equations used in the manuscript and calculator. No patient-level data are included.

## Original Model And Recalibration

Let `LP_original` be the linear predictor from the previously published five-predictor nomogram.

### Intercept Recalibration In D2

The intercept-recalibrated model estimates a new intercept while fixing the original linear-predictor coefficient at 1:

```text
logit(P) = 0.0172668 + LP_original
```

### Logistic Recalibration In D2

The logistic-recalibrated model estimates both the intercept and slope in the temporal-validation cohort:

```text
logit(P) = -0.5274978 + 0.6512315 * LP_original
```

This recalibration changes predicted probabilities but does not change patient ranking, so the AUC is unchanged.

## Updated Model Used By The Web Calculator

The online calculator uses the clinically constrained updated model. The same five predictors as the original nomogram were retained, and coefficients were re-estimated using D1 plus D2.

Reference categories:

- Modic change: no Modic change
- Pfirrmann grade: grade I

Indicator variables:

- `Modic1`, `Modic2`, and `Modic3` are 1 when the corresponding Modic type is present and 0 otherwise.
- `Pfirrmann2`, `Pfirrmann3`, `Pfirrmann4`, and `Pfirrmann5` are 1 when the corresponding grade is present and 0 otherwise.

```text
logit(P) =
  -12.738390
  + 0.032563 * Age
  + 0.178335 * BMI
  + 1.781510 * Modic1
  + 1.223347 * Modic2
  - 0.185518 * Modic3
  + 0.704227 * Pfirrmann2
  + 1.594959 * Pfirrmann3
  + 2.768031 * Pfirrmann4
  + 3.247569 * Pfirrmann5
  + 0.186172 * sROM
```

The predicted probability is:

```text
P = 1 / (1 + exp(-logit(P)))
```

## Example

For age 55 years, BMI 25 kg/m2, Modic type II, Pfirrmann grade IV, and sROM 10 degrees, the calculator gives an estimated 2-year recurrence probability of approximately 34.6%.
