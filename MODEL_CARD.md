# Model Card

## Model Name

Nomogram for rLDH After PELD, calculator and documentation version v1.1.0 (December 2026). Model coefficients are unchanged.

## Intended Use

The model estimates the probability of recurrent lumbar disc herniation within 2 years after percutaneous endoscopic lumbar discectomy.

The intended use is research communication, individualized risk estimation, and postoperative follow-up discussion. The model is not intended to make treatment-selection decisions or determine revision surgery.

## Study Context

The model comes from a prediction-model validation and updating project with three cohorts:

| Cohort | Role | Sample size | Recurrence events | Recurrence rate |
| --- | --- | ---: | ---: | ---: |
| D1 | Original development cohort | 690 | 63 | 9.1% |
| D2 | Temporal validation and recalibration cohort | 500 | 54 | 10.8% |
| D3 | Independent second-centre validation cohort | 288 | 36 | 12.5% |

## Inputs

| Predictor | Required format |
| --- | --- |
| Age | Numeric, years |
| BMI | Numeric, kg/m2 |
| Modic change | No Modic change, type I, type II, or type III |
| Pfirrmann grade | Grade I to grade V |
| sROM | Numeric, degrees |

## Output

The output is the predicted probability of 2-year recurrent lumbar disc herniation after PELD.

## Performance Summary

| Cohort | Model | AUC | Brier score | Calibration intercept | Calibration slope | CITL | O/E ratio |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| D1 | Original | 0.868 | 0.0628 | 0.000 | 1.000 | 0.000 | 1.000 |
| D2 | Original | 0.831 | 0.0775 | −0.527 | 0.651 | 0.017 | 1.011 |
| D2 | Intercept-only recalibration | 0.831 | 0.0775 | −0.539 | 0.651 | 0.000 | 1.000 |
| D2 | Logistic recalibration | 0.831 | 0.0773 | 0.000 | 1.000 | 0.000 | 1.000 |
| D3 | Original | 0.805 | 0.0965 | −0.458 | 0.514 | 0.531 | 1.468 |
| D3 | D2-derived intercept recalibration | 0.805 | 0.0964 | −0.467 | 0.514 | 0.514 | 1.449 |
| D3 | D2-derived logistic recalibration | 0.805 | 0.0963 | −0.041 | 0.790 | 0.372 | 1.346 |
| D3 | Updated | 0.846 | 0.0899 | 0.348 | 1.008 | 0.335 | 1.272 |

Compared with the original model in D3, the updated model improved AUC by 0.041 (95% CI, 0.017–0.071; paired DeLong P = 0.002) and reduced the Brier score by 0.0067 (95% CI for the difference, −0.0123 to −0.0012; paired bootstrap P = 0.018).

Temporal recalibration moved some calibration point estimates closer to their ideal values, but the paired uncertainty analysis did not establish a robust improvement in D3. Same-predictor updating improved discrimination and overall prediction error and yielded a slope closer to 1 at the point estimate. CITL and O/E still suggested residual underprediction, and individual absolute-risk estimates remain uncertain.

AUC, area under the receiver operating characteristic curve; CI, confidence interval; CITL, calibration-in-the-large (estimated with the linear predictor as an offset); O/E, observed-to-expected ratio.

## Known Limitations

- The study cohorts were retrospective.
- D3 included 288 patients and 36 recurrence events from a second institution in the same city.
- Residual underprediction remained at the point-estimate level.
- Individual predicted risks remained uncertain, particularly at higher predicted-risk levels.
- Sparse predictor categories contributed to coefficient estimation instability.
- The model does not include detailed operative, behavioural, or rehabilitation-related factors.
- Broader multicentre external validation and prospective impact studies are required before routine clinical implementation.

## Data Privacy

This repository does not include original patient-level data. The web calculator runs locally in the browser, and entered values are not transmitted or stored.
