# Model Card

## Model Name

Nomogram for rLDH After PELD, version 1.0.

## Intended Use

The model estimates the probability of recurrent lumbar disc herniation within 2 years after percutaneous endoscopic lumbar discectomy.

The intended use is research communication, individualized risk estimation, and postoperative follow-up discussion. The model is not intended to make treatment-selection decisions or determine revision surgery.

## Study Context

The model comes from a prediction-model validation and updating project with three cohorts:

| Cohort | Role | Sample size | Recurrence events | Recurrence rate |
| --- | --- | ---: | ---: | ---: |
| D1 | Original development cohort | 690 | 63 | 9.1% |
| D2 | Temporal validation and recalibration cohort | 500 | 54 | 10.8% |
| D3 | Geographic validation cohort | 288 | 36 | 12.5% |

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

Original nomogram:

| Cohort | AUC | Brier score | Calibration slope | O/E ratio |
| --- | ---: | ---: | ---: | ---: |
| D1 | 0.868 | 0.063 | 1.000 | 1.000 |
| D2 | 0.831 | 0.077 | 0.677 | 1.011 |
| D3 | 0.805 | 0.097 | 0.538 | 1.468 |

Updated nomogram in D3:

| Model | AUC | Brier score | Calibration slope | O/E ratio |
| --- | ---: | ---: | ---: | ---: |
| Original nomogram | 0.805 | 0.097 | 0.538 | 1.468 |
| Updated nomogram | 0.846 | 0.090 | 1.008 | 1.272 |

The updated model improved discrimination and probability accuracy in D3 while preserving the same five clinical predictors.

## Known Limitations

- The study cohorts were retrospective.
- The geographic-validation cohort had 288 patients and 36 recurrence events.
- Calibration at higher predicted-risk ranges has wider uncertainty.
- The model does not include postoperative adherence, rehabilitation intensity, occupational loading, or detailed surgical factors.
- The calculator should be interpreted as a research-use risk-estimation tool pending further prospective multicenter validation.

## Data Privacy

This repository does not include original patient-level data. The web calculator runs locally in the browser, and entered values are not transmitted or stored.
