# Real Estate Price Analyzer 🏡

This project builds a complete machine learning pipeline to predict house prices using the Kaggle House Prices dataset.  
It covers data cleaning, feature engineering, model training, hyperparameter tuning, and final predictions.

---

## 📌 Project Overview
- **Goal**: Predict house sale prices based on property features.  
- **Dataset**: Kaggle House Prices (train.csv, test.csv).  
- **Approach**: Compare baseline linear models with tree-based methods, then tune the best model.  
- **Outcome**: XGBoost achieved the best performance after tuning.  

---

## ⚙️ Workflow
1. **Data Cleaning**  
   - Dropped columns with excessive missing values.  
   - Imputed categorical and numerical features.  

2. **Feature Engineering**  
   - One-hot encoding for categorical variables.  
   - Train-test split for evaluation.  

3. **Model Training**  
   - Linear Regression (baseline)  
   - Ridge & Lasso Regression (regularized)  
   - Random Forest (ensemble)  
   - XGBoost (boosted trees)  

4. **Model Comparison**  
   - Evaluated RMSE and R² across all models.  
   - Visualized performance in bar charts.  

5. **Hyperparameter Tuning**  
   - GridSearchCV for Random Forest and XGBoost.  
   - Selected best parameters based on cross-validation RMSE.  

6. **Final Model & Predictions**  
   - Saved tuned XGBoost model with `joblib`.  
   - Generated predictions on test dataset.  
   - Exported results to `submission.csv`.  

---

## 📊 Results
- **Best Model**: XGBoost  
- **Performance**: Lowest RMSE, highest R² among all tested models.  
- **Key Features**: `OverallQual`, `GrLivArea`, `GarageCars`, `TotalBsmtSF`.  

![Feature Importance](data/images/screenshot.png)


---

## ✅ Conclusion
This project demonstrates an end-to-end workflow for predictive modeling on tabular data.  
XGBoost proved to be the most effective model, and the pipeline is ready for reuse, extension, or Kaggle submission.  

Future improvements could include:
- Stacking multiple models.  
- Advanced feature engineering.  
- Deeper hyperparameter optimization.  
