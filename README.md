# kaggle-ml-practice

My solutions and practice notebooks for Kaggle ML problems.

## Projects
- **Housing_prices.ipynb** — Kaggle House Prices regression using `HistGradientBoostingRegressor` on log `SalePrice`.
  - 5-fold CV RMSE: ~0.12866
  - Kaggle score: 0.12831
- **Medical Cost Personal Datasets** (`medical_cost.ipynb`) — 5-fold CV RMSE comparison on `log1p(charges)`: `RandomForestRegressor` (~0.3687), `HistGradientBoostingRegressor` (~0.3713), `DecisionTreeRegressor` (~0.3842).
- **Pima Indians Diabetes** (`Pima_indians.ipynb`) — 5-fold Stratified CV comparison: `LogisticRegression` (~0.7721 acc | ~0.8366 auc), `RandomForestClassifier` (~0.7616 acc | ~0.8374 auc), `HistGradientBoostingClassifier` (~0.7578 acc | ~0.8142 auc).
