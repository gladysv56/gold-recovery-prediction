# Gold Recovery Prediction

[🇪🇸 Leer en español](README.es.md)

Machine learning project (TripleTen Data Science bootcamp) that predicts how much gold is recovered at two stages of an ore purification process, to help optimize production and avoid running the plant with unprofitable parameters.

## Goal

Predict two targets from process data:

- `rougher.output.recovery`: gold recovery after the rougher (first) flotation stage.
- `final.output.recovery`: gold recovery in the final concentrate.

Models are compared with a combined **sMAPE** that weights the two targets:

`final sMAPE = 25% × sMAPE(rougher) + 75% × sMAPE(final)`

## Process context

Gold ore is processed in two main steps:

1. **Flotation (rougher):** the ore mixture (*rougher feed*) enters flotation banks together with reagents: xanthate (flotation promoter), sodium sulfide (sulfate) and sodium silicate (depressant). The result is a *rougher gold concentrate* and *rougher tails* (waste with little valuable metal). Stability depends on the physico-chemical state of the flotation pulp.
2. **Purification (cleaner):** the rougher concentrate goes through two purification stages (primary and secondary cleaner), producing the *final concentrate* and new tails.

Columns follow the pattern `[stage].[parameter_type].[parameter_name]` (for example `rougher.input.feed_ag`), where the type is `input`, `output`, `state` or `calculation`.

**Recovery** measures how much of the gold in the feed ends up in the concentrate of a stage: `recovery = C·(F−T) / (F·(C−T)) · 100`, with C, F and T the gold fraction in the concentrate, feed and tails of that stage. Predicting it helps optimize production and avoid running the plant with unprofitable parameters.

**sMAPE** (symmetric mean absolute percentage error) is a relative error that accounts for the scale of both the target and the prediction.

## Approach

1. **Data loading and review:** train, test and full datasets, duplicate and null checks.
2. **Metric verification:** recomputed `rougher.output.recovery` with the formula `C·(F−T) / (F·(C−T)) · 100` and compared it to the dataset column (mean absolute error ≈ 0).
3. **Train vs. test features:** identified the columns missing in the test set (intermediate outputs and calculated values, not available at prediction time).
4. **Missing values:** forward fill (`ffill`) on the input features, since the data is a time series. The target columns are **not** imputed: rows without a measured target are excluded.
5. **Exploratory analysis:** metal concentrations (Au, Ag, Pb) across purification stages, feed particle-size distributions in train vs. test, and total concentrations per stage.
6. **Anomalies:** removed rows with zero total concentration in the feed, and rows with zero recovery (plant stops or sensor failures), from training and evaluation.
7. **Modeling:** Decision Tree, Random Forest and Linear Regression (with `StandardScaler`), validated with 5-fold cross-validation and compared against a Dummy baseline. The rougher recovery model uses only rougher-stage features (that recovery does not depend on later stages); the final recovery model uses all features.
8. **Final evaluation** of the best model on the test set.

## Results

| Model | Cross-validated sMAPE |
|---|---|
| Decision Tree | 14.01 |
| Linear Regression | 9.89 |
| Dummy (mean) | 9.79 |
| **Random Forest** (`n_estimators=100`, `max_depth=10`) | **8.87** |

On the test set (5,154 of 5,485 rows evaluated, after excluding unmeasured targets and zero-recovery rows), the Random Forest reached a combined **sMAPE of 7.25** (rougher 4.36, final 8.22), versus **7.77** for the Dummy baseline evaluated on the same rows. The improvement is consistent but moderate (about 0.5 points): rougher recovery is predicted better, while final recovery, which carries 75% of the metric, remains the hardest to predict.

Possible next steps: lagged and rolling-mean features (the process is a time series) and ratios between reagents or metals, mainly to improve the final-stage prediction. The notebook takes about 4 minutes to run because of the 5-fold cross-validation of the larger Random Forest.

## Tech stack

Python, pandas, NumPy, SciPy, scikit-learn, matplotlib. Jupyter Notebook.

## Repository contents

- `recuperacion_oro.ipynb`: full analysis and models (written in Spanish).

## Data

The notebook reads `gold_recovery_train.csv`, `gold_recovery_test.csv` and `gold_recovery_full.csv` from a `data/` folder. The data files come from the TripleTen bootcamp and are not included in this repository. To run it, place the three CSVs in `data/`, install the dependencies with `pip install -r requirements.txt` and run the notebook from the repository root.

## Author

Gladys Vanesa M. G. — [LinkedIn](https://www.linkedin.com/in/gladysvanesamg) · [GitHub](https://github.com/gladysv56)
