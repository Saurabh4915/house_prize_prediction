# 🏠 House Price Prediction using Machine Learning

This project predicts house prices using multiple machine learning models. The dataset consists of features such as area, number of bedrooms, bathrooms, and other property characteristics. Various regression models are trained and evaluated to determine the best-performing model.

## 📂 Project Structure
```
|-- Predicting_House_Prices__Multiple_Models__R2_~_68_.ipynb   # Main notebook
|-- data/                                                      # Dataset (optional)
|-- README.md
```

## 🎯 Objective
To build and evaluate models that can accurately predict house prices based on input features.

## 📦 Technologies Used
| Category | Tools |
|---------|-------|
| Language | Python |
| Libraries | Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn |
| Models | Linear Regression, Decision Tree, Random Forest, Gradient Boosting |

## 🔄 Workflow
1. Import necessary libraries
2. Load and inspect the dataset
3. Perform Exploratory Data Analysis (EDA)
4. Preprocess data (handle missing values, encode categorical features, scale if needed)
5. Train multiple regression models
6. Compare model performance using evaluation metrics

## 📈 Model Performance Summary
| Model | R² Score |
|-------|:--------:|
| Linear Regression | ~0.52 |
| Decision Tree Regressor | ~0.60 |
| Random Forest Regressor | ~0.67 |
| Gradient Boosting Regressor | **~0.68 (Best)** |

## ✅ Conclusion
The Gradient Boosting model demonstrated the best performance with an R² score of approximately 0.68. Future improvements can include hyperparameter tuning and using more advanced models such as XGBoost.

## 🚀 Future Enhancements
- Hyperparameter tuning using GridSearchCV / RandomizedSearchCV
- Use XGBoost or LightGBM for improved performance
- Add external geographic pricing data for location-wise accuracy

## 🤝 Contribution
Feel free to contribute by improving model tuning, adding new features, or enhancing documentation.

---

⭐ *If you found this useful, give the repository a star!*
