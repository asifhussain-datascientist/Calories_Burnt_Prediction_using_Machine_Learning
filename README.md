# 🔥 Calories Burnt Prediction using Machine Learning

## 🧾 Project Description
This project aims to predict the **number of calories burnt** during a workout session using **Machine Learning techniques**.  
The prediction is based on **biological and activity-related parameters** such as age, height, weight, duration, heart rate, and body temperature.  

By building and comparing multiple regression models, this project demonstrates how machine learning can assist in **health and fitness analytics**, offering personalized insights and performance tracking.

---

## 🎯 Project Objective
The main goal is to develop a predictive system that can accurately estimate **calories burnt** based on a person’s physical measurements and workout data.  
Such a model can help:
- Fitness enthusiasts track calories more precisely.  
- Trainers and fitness apps recommend optimized workout plans.  
- Researchers analyze energy expenditure patterns efficiently.

---

## 💡 Project Motive
In today’s world of digital fitness, wearable devices and fitness apps rely heavily on algorithms to estimate energy burn.  
The motive behind this project is to **use machine learning models** to understand the relationship between **biological parameters** and **calorie expenditure**, and to identify which models yield the most accurate predictions.

---

## 📂 Dataset Information
Two datasets were used in this project:
- **Calories.csv**
- **Exercise.csv**

These datasets were merged based on a common user ID to form a complete dataset for model training.  

| Feature | Description |
|----------|-------------|
| `User_ID` | Unique ID of each participant |
| `Gender` | Male / Female |
| `Age` | Age of the person |
| `Height` | Height (in cm) |
| `Weight` | Weight (in kg) |
| `Duration` | Duration of the workout session (in minutes) |
| `Heart_Rate` | Average heart rate during workout |
| `Body_Temp` | Body temperature during exercise |
| `Calories` | Calories burnt (target variable) |

---

## ⚙️ Technologies Used
- **Python**
- **Pandas** — Data handling and manipulation  
- **NumPy** — Numerical operations  
- **Matplotlib & Seaborn** — Data visualization  
- **Scikit-learn** — Model development and evaluation  
- **XGBoost** — High-performance gradient boosting algorithm  

---

## 📊 Exploratory Data Analysis (EDA)
During EDA, various relationships and distributions were explored:

- A **positive linear relationship** was observed between **workout duration** and **calories burnt**.  
- Males generally showed higher calorie burn for the same workout duration.  
- The distribution of most numerical features (like Age, Height, and Weight) followed a **normal distribution**.  
- Highly correlated features like **Weight** and **Duration** were removed to prevent data leakage.

Key Visualizations:
- Scatter plots between features and calories  
- Correlation heatmap  
- Distribution plots for continuous variables  

---

## 🧠 Data Preprocessing
1. **Merged datasets** (`Calories.csv` and `Exercise.csv`) on `User_ID`.  
2. **Encoded categorical variables** (`male` → 0, `female` → 1).  
3. **Removed correlated features** to avoid redundancy.  
4. **Normalized** the numerical features using `StandardScaler`.  
5. **Split the dataset** into training (90%) and validation (10%) sets.

---

## 🧩 Model Building and Training
Five regression models were trained and evaluated:

| Model | Training MAE | Validation MAE |
|--------|---------------|----------------|
| Linear Regression | 17.89 | 18.00 |
| Lasso Regression | 17.91 | 17.99 |
| Ridge Regression | 17.89 | 18.00 |
| Random Forest Regressor | **3.98** | **10.45** |
| XGBoost Regressor | **7.89** | **10.12** |

---

## 🏁 Model Evaluation
- The performance metric used was **Mean Absolute Error (MAE)**.  
- **XGBoost** and **Random Forest Regressor** achieved the **lowest MAE**, indicating the best performance.  
- **Linear models** performed moderately but couldn’t capture complex relationships effectively.

---

## 📈 Result Summary
✅ **Best Performing Models:**  
- **XGBoost Regressor**  
  - Training Error: 7.89  
  - Validation Error: 10.12  

- **Random Forest Regressor**  
  - Training Error: 3.98  
  - Validation Error: 10.45  

These results suggest that **ensemble-based models** like Random Forest and XGBoost are highly effective for calorie prediction tasks due to their ability to handle non-linear dependencies between variables.

---

## 🧾 Conclusion
This project demonstrates how various **machine learning regression models** can be used to predict calories burnt based on workout and physiological data.  
Key takeaways:
- **Duration** and **Heart Rate** are strong predictors of calorie expenditure.  
- **Random Forest** and **XGBoost** outperform simpler linear models.  
- Proper feature scaling and correlation handling significantly improve model stability.

---

## 🚀 Future Enhancements
- Implement **deep learning models** (e.g., Neural Networks).  
- Collect additional real-world features such as **activity type**, **intensity**, and **metabolic rate**.  
- Integrate the model into a **fitness tracking app** for real-time calorie prediction.  
- Optimize the model for wearable device integration.

---
