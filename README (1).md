# calibration-and-abstention

A small preliminary experiment on probability calibration and selective prediction. It is **not** a clinical tool, and nothing here supports medical use.

## Research Question

How well calibrated are the predicted probabilities of Logistic Regression and Random Forest, and how does abstaining on low-confidence predictions affect the error rate?

## Dataset

[UCI Heart Disease](https://archive.ics.uci.edu/dataset/45/heart+disease), Cleveland subset (`processed.cleveland.data`): 303 records, 13 features.

- **Target:** `num` (0-4), binarized to `0` (no disease) and `1` (values 1-4).
- **Missing values:** coded `?`, occurring in `ca` and `thal`. They are imputed inside the pipeline (median for `ca`, most frequent for `thal`), fitted on training data only.

## Methodology

- **Split:** stratified 80/20 train/test, `random_state=42`, made before any fitting.
- **Preprocessing:** a `Pipeline` with imputation, scaling of numeric features and one-hot encoding of categorical features.
- **Models:** Logistic Regression (`max_iter=1000`) and Random Forest (300 trees). No hyperparameter tuning.
- **Post-hoc calibration:** sigmoid scaling with 5-fold cross-validation on the training set. Raw and calibrated results are both reported.
- **Calibration metrics:** Brier score and Expected Calibration Error (ECE) on the positive-class probability, with 10 equal-width bins. ECE with 5 and 15 bins and bootstrap 95% intervals are also reported.
- **Abstention:** abstain when `max(p, 1 - p) < threshold`, sweeping thresholds from 0.50 to 1.00.
- **Risk-coverage:** selective error rate among retained cases against the fraction of cases retained.

## Preliminary Results

| Model | Variant | Accuracy | Brier | ECE (10 bins) |
|---|---|---|---|---|
| Logistic Regression | raw | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] |
| Logistic Regression | sigmoid | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] |
| Random Forest | raw | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] |
| Random Forest | sigmoid | [TBD — run notebook] | [TBD — run notebook] | [TBD — run notebook] |

**Selective prediction:** [TBD — run notebook]

The figure is written to `figures/calibration_risk_coverage.png` when the notebook runs.

## Limitations

- **Preliminary experiment:** one split, no tuning, no external validation.
- **Small sample:** the test set has about 60 cases, so ECE depends heavily on binning and differences between models may be noise.
- **Single-center data:** the Cleveland subset is old and from one site. Results may not transfer to other populations or clinical settings.
- **Selective prediction reduces coverage:** a lower error rate on retained cases says nothing about what happens to abstained cases.
- **Subgroup shift:** abstention may change the sex mix or disease prevalence of the retained cases. Subgroups are too small for firm conclusions.
- **Exploratory thresholds:** the sweep is evaluated on the test set. Choosing a threshold needs separate validation data.
- **Uncertainty measure:** maximum predicted probability is a simple confidence score. It does not detect out-of-distribution inputs.
- **Bootstrap intervals** reflect test-set sampling only, not variation from the split or training.

## How to reproduce

Requires Python 3.12. The data are downloaded on the first run. Without network access, place the original file at `data/processed.cleveland.data`, or a CSV with UCI column names and coding (in the original row order) at `data/cleveland.csv`.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace calibration_and_abstention.ipynb
```

Outputs:

- `figures/calibration_risk_coverage.png`
- `results/metrics.csv`
- `results/risk_coverage.csv`
- `results/retained_composition.csv`

The notebook prints library versions and the data file's SHA-256. Record both alongside any reported results. Small numerical differences across platforms are possible.
