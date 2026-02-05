# House Price Prediction using Machine Learning

## Project Overview
This project focuses on predicting house prices using machine learning models.  
The dataset contains both numerical and categorical features, with missing values, outliers, and ordered (ordinal) categories.

The goal was to:
- Clean and prepare the data properly
- Engineer meaningful features
- Try multiple regression models
- Compare their performance
- Tune the best models and select a final one

---

## Dataset
- Real estate housing dataset (similar to Kaggle House Prices)
- ~79 features
- Mix of numerical and categorical variables
- Contains missing values and outliers

Target variable:
- **SalePrice**

---

## Data Cleaning & Preprocessing

### Missing Values
- Numerical features were filled using **median**
- Categorical features with structural missing values (e.g. no garage, no pool) were filled with `"None"`
- High-missing columns like `Alley`, `PoolQC`, `Fence` were handled carefully

### Feature Engineering
New features were created to improve model performance:
- `HouseAge = YrSold - YearBuilt`
- `YearsSinceRemodel = YrSold - YearRemodAdd`
- Garage age derived from `GarageYrBlt`

Negative values were checked and corrected where needed.

---

## Encoding Strategy

### Ordinal Encoding
Used for features with natural order:
- Quality features (`Ex`, `Gd`, `TA`, `Fa`, `Po`)
- Condition and exposure-related columns

Example mapping:
Po = 1
Fa = 2
TA = 3
Gd = 4
Ex = 5
None = 0


### One-Hot Encoding
Used for nominal categorical features where no order exists, such as:
- SaleCondition
- Neighborhood
- Exterior type

---

## Models Trained
The following regression models were trained and evaluated:

- Lasso Regression
- Ridge Regression
- K-Nearest Neighbors Regressor
- Decision Tree Regressor
- Random Forest Regressor
- AdaBoost Regressor
- Gradient Boosting Regressor
- XGBoost Regressor

All models were trained using the same preprocessing pipeline for fair comparison.

---

## Model Performance (Before Tuning)

| Model | Test R² |
|-----|-------|
| Lasso | 0.72 |
| Ridge | 0.88 |
| KNN | 0.81 |
| Decision Tree | 0.79 |
| Random Forest | 0.90 |
| AdaBoost | 0.85 |
| Gradient Boosting | 0.91 |
| XGBoost | 0.89 |

Tree-based ensemble models performed significantly better than linear models.

---

## Hyperparameter Tuning
Hyperparameter tuning was applied to the best-performing models:
- Random Forest
- Gradient Boosting
- XGBoost

GridSearch / RandomizedSearch was used to improve generalization.

---

## Final Model Performance (After Tuning)

| Model | Train R² | Test R² |
|----|--------|--------|
| Random Forest | 0.98 | 0.87 |
| Gradient Boosting | 0.98 | 0.91 |
| **XGBoost (Final Model)** | **0.99** | **0.92** |

---

## Final Model Selection
**XGBoost Regressor** was selected as the final model because:
- Highest test R² score
- Lowest prediction error
- Strong generalization performance
- Handles non-linearity and feature interactions well

---

## Results Summary
- Achieved **~92% accuracy (R²)** on test data
- Average prediction error around **$15,000**
- Significant improvement compared to earlier models (R² ~0.5–0.6)

---

## Key Learnings
- Proper handling of missing values matters more than model choice
- Feature engineering improves performance significantly
- Ordinal encoding should be used only where order exists
- Tree-based ensemble models perform best for structured data

---

## Future Improvements
- Cross-validation
- Feature importance analysis
- SHAP values for model interpretability
- Deployment as a web application

---

## Tools & Libraries
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib / Seaborn

---

## Author
Built as a learning and portfolio project to improve practical machine learning skills.
