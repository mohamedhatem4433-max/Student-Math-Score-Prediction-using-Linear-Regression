# Student-Math-Score-Prediction-using-Linear-Regression
## 7. Report

### What we did
| Step | What happened |
|---|---|
| **Data** | 30,641 students, 14 columns (after dropping `Unnamed: 0`). No duplicate rows. |
| **Missing values** | 9 columns had missing values. The highest was `TransportMeans` (10.23%), the rest were between 2% and 6%. They were filled with the **median**, learned from the training set only. |
| **Outliers** | Checked with IQR. Every column had less than 1% outliers, so they were **kept** (they are real scores, not errors). |
| **EDA** | Histogram of `MathScore` (mean ≈ 66.6), pairplot and correlation matrix of the numeric columns. |
| **Encoding** | `ParentEduc` and `WklyStudyHours` → Label Encoding. The other 8 categorical columns → One-Hot Encoding (`drop_first=True`). Result: **19 features**. |
| **Split** | 80% train (24,512 rows) / 20% test (6,129 rows), `random_state=42`. |
| **Model** | `LinearRegression` trained on all 19 features to predict `MathScore`. |

### Results (test set)
| Metric | Value |
|---|---|
| MSE | 30.47 |
| RMSE | 5.52 |
| MAE | 4.41 |
| R² | **0.869** |
².


