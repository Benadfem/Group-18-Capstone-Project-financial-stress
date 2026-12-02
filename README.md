# Group 18 Capstone: Liquidity Stress Prediction

Predict whether a mobile-money customer will experience **liquidity stress in the next 30 days**
(`liquidity_stress_next_30d`, binary) from profile, six months of transaction behaviour, and balances.

## Team
| Role | Member | Notebook |
|---|---|---|
| EDA | Faith Amanze | `notebooks/01_eda.ipynb` |
| Feature engineering | _TBD_ | `notebooks/02_features.ipynb` |
| Modelling | _TBD_ | `notebooks/03_modelling.ipynb` |
| Interpretation and report | _TBD_ | `notebooks/04_interpretation.ipynb` |

## Data
Place `Train.csv` and `Test.csv` in `data/` (not committed because of size; get them from the team Drive).
`data/data_dictionary.csv` describes every column.

- Train: 40,000 rows, 183 features + target (85% no stress / 15% stress)
- Test: 30,000 rows, no target
- Rows are customer snapshots: 10,000 customers x 4 snapshots in train, and the same customers appear in test.
  **Always validate with `GroupKFold` by customer** (see `01_eda.ipynb`, Section 5).

## Setup
```bash
pip install -r requirements.txt
jupyter notebook
```

## Team agreements
- Customer key = `arpu|age|gender|region|smartphone|segment|earning_pattern` (see `01_eda.ipynb`)
- Metrics: PR-AUC (primary), ROC-AUC, F1, recall. Not accuracy.
- One person per notebook. Work on your own branch; merge through pull requests.

## Deliverables checklist
- [ ] Documented notebook with full analysis
- [ ] Visualisations
- [ ] Model evaluation and comparison
- [ ] Summary of findings and recommendations
- [ ] Explanation of approach and decisions
