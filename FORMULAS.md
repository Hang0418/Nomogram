# Model Formulas

This page documents the model equations used in the manuscript and calculator. No patient-level data are included.

## Original Model And Recalibration

### Locked Original Model

The original five-predictor model was reconstructed using the preserved D1 development dataset and original predictor coding.

```text
LP_original =
  -29.153990
  + 0.036870 * Age
  + 0.292888 * BMI
  + 1.704039 * Modic1
  + 1.192677 * Modic2
  - 0.156465 * Modic3
  + 14.944947 * Pfirrmann2
  + 15.274355 * Pfirrmann3
  + 16.690166 * Pfirrmann4
  + 16.545856 * Pfirrmann5
  + 0.144254 * sROM
```

Age, BMI, and sROM are expressed in years, kg/m², and degrees, respectively. Continuous predictors were entered on their original scales without standardisation or other transformations. Modic change and Pfirrmann grade use binary indicators, with no Modic change and Pfirrmann grade I as reference categories. Patients with missing predictor values were excluded from the primary analysis without imputation.

Coefficients are displayed to six decimal places for reporting; full precision was used in the statistical analyses. The original model's predicted probability is `1 / (1 + exp(-LP_original))`.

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

### Recalibration Parameter Uncertainty

| Recalibration method | Parameter | Estimate | 95% CI |
| --- | --- | ---: | --- |
| Intercept-only | Intercept | 0.017267 | −0.370 to 0.362 |
| Intercept-only | Slope | 1 (fixed) | — |
| Logistic | Intercept | −0.527498 | −1.237 to 0.107 |
| Logistic | Slope | 0.651231 | 0.328 to 1.020 |

Percentile confidence intervals were estimated using 2,000 patient-level bootstrap resamples of D2. Both recalibration equations were applied unchanged to D3.

## Computational Equivalence Audit

A patient-level computational equivalence audit included all 690 patients in D1. No predictor input or outcome discrepancies were identified.

- Maximum absolute coefficient difference: 2.85 × 10⁻⁸.
- Maximum absolute prediction difference between the fitted GLM and explicit equation: 1.68 × 10⁻¹⁴.
- Maximum absolute difference between stored and independently calculated predictions: 1.11 × 10⁻¹⁵.
- Reproduced AUC: 0.868 (95% CI, 0.822–0.913).

The audit verified equivalence across implementations of the reconstructed model, not direct equivalence to the unavailable original serialised model object.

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
