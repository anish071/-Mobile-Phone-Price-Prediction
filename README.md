# 📱 Mobile Phone Price Prediction

## 📌 About
Machine Learning project to analyze mobile phone features and predict their prices.

## 🎯 Objectives
- Analyze mobile phone specifications
- Perform data preprocessing and EDA
- Select important features
- Build and compare ML models
- Identify important features for pricing

## 📊 Dataset
- 541 mobile phone records
- Target: `Prize`
- Features include Memory, RAM, Battery, Cameras, Model and Processor

## 🤖 Models
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## 📈 Results

| Model | RMSE | R² |
|---|---:|---:|
| Linear Regression | 7443.50 | 0.5980 |
| **Decision Tree** | **4417.59** | **0.8584** |
| Random Forest | 5256.81 | 0.7995 |

🏆 **Best Model: Decision Tree**

## ⭐ Important Features
1. Front Camera
2. Google Pixel 7
3. Memory
4. Rear Camera
5. RAM

## 🛠️ Technologies
Python • Pandas • NumPy • Matplotlib • Seaborn • Scikit-learn • Jupyter Notebook

## ✅ Conclusion
The Decision Tree model achieved the best performance with an **R² score of 0.8584**. Front Camera was the most influential feature in price prediction.

## 👨‍💻 Project Type
**Data Science / Machine Learning**
