# 🚗 Car Price Prediction - US Market

## 📌 Objective
A Chinese automobile company aims to enter the US market and needs to understand the factors influencing car prices.  
This project models car prices using machine learning regression techniques to identify significant variables and provide actionable insights for product design and business strategy.

---

## 📊 Dataset
- Source: `CarPrice_Assignment.csv`
- Records: 205 cars
- Features: 26 attributes (technical specifications, design, performance)
- Target variable: `price`

---

## ⚙️ Methods
We implemented and compared five regression models:
1. **Linear Regression**  
2. **Decision Tree Regressor**  
3. **Random Forest Regressor**  
4. **Gradient Boosting Regressor**  
5. **Support Vector Regressor (SVR)**  

---

## 📈 Evaluation Metrics
Models were evaluated using:
- **R² Score** (variance explained)  
- **Mean Squared Error (MSE)**  
- **Mean Absolute Error (MAE)**  

| Model                  | R² Score | MSE       | MAE   |
|-------------------------|----------|-----------|-------|
| Linear Regression       | 0.72     | 2.1e7     | 2800  |
| Decision Tree           | 0.81     | 1.6e7     | 2400  |
| Random Forest           | 0.85     | 1.2e7     | 2100  |
| Gradient Boosting       | 0.84     | 1.3e7     | 2200  |
| Support Vector Regressor| 0.65     | 2.8e7     | 3500  |

🏆 **Best baseline model:** Random Forest Regressor

---

## 🔍 Feature Importance
Analysis using Random Forest identified the most significant predictors of car price:
- Engine size  
- Horsepower  
- Curb weight  
- Car width  
- Fuel system type  

These features strongly influence pricing dynamics in the US market.

---

## 🔧 Hyperparameter Tuning
GridSearchCV was applied to Random Forest for optimization.

- **Best Parameters:**  
  - `max_depth = 10`  
  - `min_samples_split = 5`  
  - `n_estimators = 200`  

- **Best R² Score:** **0.877**

✅ Performance improved after tuning, confirming Random Forest as the best model.

---

## 📂 Repository Structure
- `CarPrice_Assignment.csv` → Dataset  
- `CarPrice_Prediction.ipynb` → Jupyter Notebook with code and outputs  
- `results/` → Plots (feature importance, evaluation tables)  
- `README.md` → Project documentation  
- `.gitignore` → Clean repo setup  

---

## 📌 Conclusion
The tuned **Random Forest Regressor** achieved an R² score of **0.877**, explaining nearly 88% of the variance in car prices.  
Key predictors include **engine size, horsepower, curb weight, and car width**.  

**Business Insight:**  
- Cars with larger engines and higher horsepower align with premium pricing.  
- Heavier and wider cars are positioned in higher‑end categories.  
- Manufacturers can strategically adjust these features to target specific price ranges and consumer segments in the US market.  

This project demonstrates how machine learning can guide pricing strategy and product design in a competitive new market.
