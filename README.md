# Forced Displacement Prediction

This is a repository dedicated to a research on the forced people displacement prediction.

## Overview

Currently, the models trained in the project predict the monthly number of asylum seekers from an origin country to a destination country.

## Data

- **Asylum applications:** Eurostat table [`migr_asyappctzm`](https://ec.europa.eu/eurostat/databrowser/view/migr_asyappctzm/default/table?lang=en)
- **Economic indicators:** World Bank reports (food price inflation, diesel fuel prices, exchange rates)

Find more details about data processing in the `scripts` folder.

## Models

All predictors use a one-month lag ($t-1$).

**Baseline**

```
log(AS_t) = (1/6) * sum_{k=1..6} log(AS_{t-k})
```

**GLMM 1.1** (outcome history only)

```
log(ASYLUM_SEEKERS) ~ log(ASYLUM_SEEKERS_LAG1)
                    + log(ASYLUM_SEEKERS_ORIG_LAG1)
                    + log(ASYLUM_SEEKERS_DEST_LAG1)
                    + (1 | Origin Country) + (1 | Destination Country)
```

**GLMM 1.2** (outcome history + economic predictors)

```
log(ASYLUM_SEEKERS) ~ log(ASYLUM_SEEKERS_LAG1)
                    + log(ASYLUM_SEEKERS_ORIG_LAG1)
                    + log(ASYLUM_SEEKERS_DEST_LAG1)
                    + ORIGIN_POPULATION:FOOD_PRICE_INFLATION
                    + ORIGIN_POPULATION:MAX_OC_CHNG_RAT_FUEL_DIESEL
                    + ORIGIN_POPULATION:MAX_HL_CHNG_RAT_FUEL_DIESEL
                    + ORIGIN_POPULATION:MAX_OC_CHNG_RAT_EXCH_RATE
                    + ORIGIN_POPULATION:MAX_HL_CHNG_RAT_EXCH_RATE
                    + (1 | Origin Country) + (1 | Destination Country)
```

## Results

The data were split completely at random into train (70%) and test (30%) sets.

| Model | Train RMSE | Test RMSE | Train R² | Test R² |
|---|---|---|---|---|
| 0. Baseline (6-month avg) | 0.6112545 | 0.6170532 | 0.8820643 | 0.8790054 |
| 1.1 GLMM, only outcome history | 0.6597173 | 0.6627454 | 0.8626221 | 0.8604229 |
| 1.2 GLMM, outcome + economic | 0.6596220 | 0.6628173 | 0.8626618 | 0.8603926 |

## Limitations and next steps

- Predictors use only a 1-month lookback window. People are unlikely to decide to move so quickly, so longer-period aggregates should be used.
- Predictors cover only a tiny portion of the factors behind forced displacement. More factors, ideally non-correlating, should be added, especially those tied to conflicts and border laws.
- The model may perform differently for origins and destinations of different scales.
