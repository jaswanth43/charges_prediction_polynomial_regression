# Medical Insurance Cost Prediction using Polynomial Regression

## 📌 About the Project

Polynomial Regression is an extension of Linear Regression that models nonlinear relationships by introducing polynomial features such as squared or cubic terms. It is useful when the relationship between the input variables and the target variable cannot be represented accurately by a straight line.

In this project, Polynomial Regression was applied to predict **medical insurance charges** and its performance was compared with a standard Linear Regression model. The results show that polynomial features improve the model's ability to capture complex patterns in the data.

---

## 📚 What I Learned

- Understood the concept of **Polynomial Regression** and how it extends Linear Regression.
- Learned how to generate polynomial features using `PolynomialFeatures` from Scikit-learn.
- Performed Exploratory Data Analysis (EDA) to understand feature relationships.
- Encoded categorical variables before training machine learning models.
- Trained and evaluated both Linear Regression and Polynomial Regression models.
- Compared models using evaluation metrics such as **R² Score, MAE, and RMSE**.
- Visualized predictions and analyzed model performance using plots.

---

## 📊 Outcomes

| Model | R² Score | MAE | RMSE |
|--------|---------:|------------:|------------:|
| Linear Regression | **0.8069** | **4177.05** | **5956.34** |
| Polynomial Regression | **0.8825** | **2867.32** | **4646.06** |

### Key Observations
- Polynomial Regression achieved a higher **R² Score**, indicating a better fit to the data.
- It reduced both **Mean Absolute Error (MAE)** and **Root Mean Squared Error (RMSE)** compared to Linear Regression.
- The model was able to capture nonlinear patterns more effectively, resulting in improved prediction accuracy.

---

## ✅ Conclusion

This project demonstrates that Polynomial Regression can outperform Linear Regression when the underlying relationships in the data are nonlinear. By introducing polynomial features, the model achieved better predictive performance and lower error metrics on the medical insurance dataset.

Overall, this project strengthened my understanding of feature engineering, regression techniques, model evaluation, and the practical application of Polynomial Regression in real-world prediction tasks.