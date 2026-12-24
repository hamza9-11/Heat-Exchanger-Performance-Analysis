# Heat Load Prediction from Noisy Process Data

Regression on synthetic heat exchanger data: how well can a model predict the heat load from noisy sensor readings, and how far can the result be trusted?

## Summary

- **Task:** predict the heat load of a heat exchanger (kW) from two noisy readings: hot inlet temperature and cold inlet mass flow.
- **Data:** 10,000 rows from a DWSIM simulation, with noise added by the dataset author. It is synthetic data, not plant data.
- **Result:** on the test set, linear regression reaches R2 = 0.491 and a tuned random forest reaches R2 = 0.499. Both clearly beat a mean baseline (R2 about 0). The forest is only slightly better.
- **Why R2 is low:** noise in the target alone limits R2 to about 0.57. Against the true (clean) heat load, the models reach R2 = 0.85 to 0.87.
- **Main limitation:** the outlet temperature columns of the dataset are physically inconsistent (see [Limitations](#limitations)). This project is a regression exercise on simulated data. It is not a model of a real heat exchanger.

## Data

- **Source:** "Heat Exchanger Dataset: Parametric Study" by `kuriangeorge` on [Kaggle](https://www.kaggle.com/datasets/kuriangeorge/heat-exchanger-dataset-parametric-study), generated with DWSIM v9.0.2. License: MIT (see `data/LICENSE.txt` and `data/README.md`).
- **Structure:** 10,000 rows. They form a regular grid of 100 hot inlet temperatures (373.15 to 573.15 K) and 100 cold inlet mass flows (0.5 to 5.0 kg/s).
- **Noise:** each variable has a clean column and a `_noisy` column. According to the dataset documentation, the noise is Gaussian.
- **Columns used:** inputs `hot_inlet_temperature_k_noisy` and `cold_inlet_mass_flow_kg_s_noisy`; target `hx_1_heat_load_kw_noisy`. The clean heat load is used only to evaluate the models.

| Variable | Std of clean values | Std of the noise |
|---|---|---|
| Hot inlet temperature | 58.3 K | 23.9 K |
| Cold inlet mass flow | 1.31 kg/s | 0.152 kg/s |
| Heat load | 19.2 kW | 16.4 kW |

The noise in the heat load is almost as large as the variation of the heat load itself.

![Clean and noisy data](figures/clean_vs_noisy.png)

## Method

1. **Split:** one random 80/20 split by row (8,000 train, 2,000 test), seed 42, done before any outlier check, scaling or modeling. The clean and noisy columns of a row always stay together.
2. **Outliers:** none removed. The IQR rule flags 0 training rows (k = 3) or only 24 of 8,000 (k = 1.5), so no rows were removed.
3. **Models:** a baseline that predicts the training mean, linear regression (with scaling, in a pipeline), and a random forest (200 trees). The forest's `min_samples_leaf` was chosen by 5-fold cross-validation on the training set from 1, 10, 30, 100 and 300. The best value was 100. The default value (1) overfits the noise (CV R2 = 0.392).
4. **Evaluation:** models are compared with 5-fold cross-validation on the training set (mean ± std). The test set was used once, at the end. Metrics: R2, MAE and RMSE. Because the data is synthetic, the predictions are also compared with the clean heat load.
5. **Extrapolation test:** models are trained on the lowest 80% of temperatures (up to 533 K) and tested on the highest 20%.

## Results

**Cross-validation (training set, noisy target)**

| Model | R2 | MAE (kW) | RMSE (kW) |
|---|---|---|---|
| Mean baseline | -0.001 ± 0.001 | 20.48 ± 0.34 | 25.18 ± 0.49 |
| Linear regression | 0.478 ± 0.018 | 14.28 ± 0.17 | 18.17 ± 0.24 |
| Random forest (leaf size 100) | 0.486 ± 0.019 | 14.17 ± 0.17 | 18.03 ± 0.23 |

The forest was better than linear regression in all 5 folds, by 0.002 to 0.015 R2.

**Test set (2,000 rows, used once)**

| Model | R2 (noisy target) | MAE (kW) | RMSE (kW) | R2 (clean target) | RMSE (clean target, kW) |
|---|---|---|---|---|---|
| Mean baseline | 0.000 | 20.67 | 25.27 | -0.001 | 19.30 |
| Linear regression | 0.491 | 14.19 | 18.03 | 0.849 | 7.49 |
| Random forest (leaf size 100) | 0.499 | 14.12 | 17.89 | 0.868 | 7.00 |

![Model comparison](figures/cv_comparison.png)

- **Reference value:** if the noisy heat load is predicted with the true heat load, R2 is 0.572 (training set). A model that knew the true heat load exactly could not do better on average. The models stay below this value because they only see noisy inputs, so they cannot recover the true heat load exactly. It is a reference, not a theoretical limit of the task.
- **Linear regression vs random forest:** the difference is small (about 0.01 R2, about 0.1 kW MAE). The data does not support a strong claim that one model is better.

![Predicted vs actual](figures/predicted_vs_actual.png)

**Extrapolation test (error against the clean heat load)**

| Model | Setting | RMSE (kW) | Bias (kW) |
|---|---|---|---|
| Linear regression | extrapolation | 8.70 | -4.31 |
| Linear regression | same temperature range, trained on all temperatures | 8.42 | -2.62 |
| Random forest | extrapolation | 12.19 | -11.60 |
| Random forest | same temperature range, trained on all temperatures | 6.56 | -4.09 |

The random forest cannot predict above the values it saw in training, so its error almost doubles outside the training range. Linear regression continues the trend and degrades much less. Bias is the mean of (prediction minus true heat load), so a negative value means under-prediction. The "same temperature range" rows use the 387 test rows above the cutoff, so the comparison with the extrapolation rows is approximate.

![Extrapolation](figures/extrapolation.png)

## Limitations

1. **The dataset is physically inconsistent.** The checks are in the notebook:
   - The cold outlet temperature is 2011.51 K in all 10,000 rows, higher than any hot inlet temperature (maximum 573.15 K).
   - The hot outlet temperature is higher than the hot inlet temperature in 206 rows, although the heat load is positive.
   - The hot outlet temperature behaves as if the hot inlet temperature were fixed at about 393 K.
   - I could not check the heat load with an energy balance, because the cold inlet temperature and the fluids are not documented. The cause of the inconsistency is unknown.
   - The LMTD column is numerically equal to the heat load, so it is not used as an input.
2. **The noise is synthetic.** It is not calibrated to any real sensor. The temperature noise is large (std 23.9 K).
3. **The task is small.** There are two inputs on a regular grid, and the clean heat load is a smooth function of them (see the first figure). The results should not be generalized to real plants.
4. **One split, one cutoff.** The test result comes from a single random split. The extrapolation test uses one cutoff, and 24% of its test rows have a noisy temperature below the cutoff, so it is only partly outside the training range.
5. **Limited model search.** Only two model types were compared, and only one parameter of the forest was tuned.
6. **No validation on real data.**

## Reproduce

Results in this README were produced with Python 3.12.7 and the versions in `requirements.txt`.

```
pip install -r requirements.txt
```

Then open `heat_load_regression.ipynb` in Jupyter or VS Code (install `jupyter` or `ipykernel` if needed) and run all cells. The notebook saves the figures in `figures/`.

## Repository structure

```
heat_load_regression.ipynb   analysis: data checks, models, evaluation, figures
data/                        dataset, its license and its documentation
figures/                     figures used in this README
requirements.txt             pinned library versions
```
