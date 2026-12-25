# Air Quality Index (AQI) Prediction — Model Evaluation Results

## Project overview
This project predicts the numerical **Air Quality Index (AQI)** using air-pollutant measurements and weather-related features.

- **Problem type:** Supervised learning — regression
- **Dataset size:** 3,000 rows and 14 columns
- **Target variable:** `AQI`
- **Input features (11):** `PM2.5`, `PM10`, `NO2`, `SO2`, `CO`, `O3`, `NH3`, `Temperature`, `Humidity`, `Wind_Speed`, `Rainfall`
- **Excluded columns:** `Date` and `AQI_Category`
- **Duplicate rows:** 0
- **Train/test split:** 80% training (2,400 rows), 20% testing (600 rows)
- **Random state:** 42

## Data preprocessing
1. Loaded the CSV dataset using Pandas.
2. Checked missing values and duplicate records.
3. Filled missing values with `0`, matching the preprocessing approach in the notebook.
4. Removed `Date` and `AQI_Category` from the predictors; used `AQI` as the regression target.
5. Split the data into training and testing sets.
6. Applied `StandardScaler` to the training data and used the *same fitted scaler* to transform the test data for scale-sensitive models (SVR, Linear Regression and KNN). Decision Tree and Random Forest were trained on the original numeric features because tree-based models do not require feature scaling.

## Model evaluation

The following results were recalculated from the supplied CSV using the notebook's model choices and train/test split.

| Model | R² Score | MAE | MSE | RMSE |
|---|---:|---:|---:|---:|
| Random Forest Regressor | **0.9731** | **5.0348** | **78.7233** | **8.8726** |
| Decision Tree Regressor | 0.9595 | 6.8412 | 118.3685 | 10.8797 |
| K-Nearest Neighbors Regressor | 0.8702 | 13.0916 | 379.8366 | 19.4894 |
| Linear Regression | 0.7573 | 20.0320 | 710.1467 | 26.6486 |
| Support Vector Regressor (SVR) | 0.6441 | 17.4950 | 1041.2660 | 32.2687 |

### Best-performing model
The **Random Forest Regressor** performed best among the five tested models:

- R² Score: **0.9731**
- Mean Absolute Error (MAE): **5.0348**
- Mean Squared Error (MSE): **78.7233**
- Root Mean Squared Error (RMSE): **8.8726**

An R² score of approximately 0.973 indicates that the model explains about 97.31% of the variance in AQI on this test split. The MAE indicates an average absolute prediction error of about 5.03 AQI units on this test set.

## Model configuration
- Algorithm: `RandomForestRegressor`
- `n_estimators=250`
- `random_state=42`

## Important evaluation note
The original notebook used `fit_transform()` separately on both the training and test sets for `StandardScaler`. That is not the correct way to scale test data: the scaler should be fitted only on the training data, then reused with `transform()` on the test data. The results in this report were recalculated with that correction. The tree-based models were evaluated on the original numeric features, which is appropriate for these models.

## Limitations and next steps
- Missing values were replaced with zero to preserve the notebook's original approach. In a future iteration, compare this with median imputation and assess whether zero is a meaningful replacement for each feature.
- The reported scores come from one random train/test split. Cross-validation and an independent external test set would provide a stronger estimate of generalization.
- These results evaluate model performance on the supplied dataset; they do not establish real-world air-quality monitoring accuracy.

