# House Price Prediction using XGBoost Regressor — Results Report

## Dataset
- Source: `kc_house_data.csv` (King County house sales)
- Rows: 21,613 | Columns: 21
- Target: `price`

## Feature Engineering
- Parsed `date` into sale year/month
- `house_age`, `renovated` flag
- `sqft_per_bed`
- Dropped `id`, `date`

## Model
- XGBRegressor (n_estimators=500, learning_rate=0.05, max_depth=6, subsample=0.8 , colsample_bytree=0.8)
- Train/test split: 80/20, random_state=42

## Results (test set)
- MAE: 65,861.95
- RMSE: 137,044.29
- R²: 0.8758

## Artifacts
- `House_Price_Prediction.ipynb` (single notebook with all steps and outputs)
