<div align="center">

# ✈️ British Airways Data Science Job Simulation

### Customer Booking Prediction using Machine Learning

[![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-black?style=for-the-badge&logo=pandas)](https://pandas.pydata.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?style=for-the-badge&logo=scikitlearn)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter)](https://jupyter.org/)

*A Data Science Virtual Experience Program by Forage*

</div>

---

# 📌 Overview

This project was completed as part of the **British Airways Data Science Virtual Experience Program** hosted on **Forage**.

The objective was to analyze airline customer booking behaviour and build a machine learning model capable of predicting whether a customer would complete a booking.

The project also includes a lounge eligibility estimation framework for Heathrow Terminal 3.

---

# 🚀 Project Workflow

```text
Business Problem
        │
        ▼
Data Collection
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Feature Engineering
        │
        ▼
Random Forest Model
        │
        ▼
Model Evaluation
        │
        ▼
Business Insights
```

---

# 🛠 Technologies Used

| Category | Tools |
|-----------|-------|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Development | Jupyter Notebook |

---

# 📊 Exploratory Data Analysis

## Booking Completion Distribution

<p align="center">
<img src="images/booking_distribution.png" width="700">
</p>

Most customers **did not complete their booking**, indicating a class imbalance in the dataset.

---

# 🤖 Machine Learning Model

### Model Used

✅ Random Forest Classifier

### Model Performance

| Metric | Score |
|---------|-------|
| Accuracy | **66.2%** |
| ROC-AUC | **0.772** |

---

# 📈 Confusion Matrix

<p align="center">
<img src="images/confusion_matrix.png" width="600">
</p>

The confusion matrix illustrates the model's prediction performance across booking completion classes.

---

# 🔍 Feature Importance

<p align="center">
<img src="images/feature_importance.png" width="900">
</p>

The model identified the following variables as the most influential:

| Rank | Feature |
|------|---------|
| 🥇 | Booking Origin |
| 🥈 | Route |
| 🥉 | Flight Duration |
| 4 | Length of Stay |

These insights can help British Airways improve targeted marketing strategies and optimize customer conversion.

---

# 📂 Repository Structure

```text
British-Airways-Data-Science-Job-Simulation/
│
├── README.md
├── requirements.txt
├── LICENSE
│
├── data/
│   └── customer_booking.csv
│
├── notebooks/
│   └── British_Airways_Booking_Prediction.ipynb
│
├── images/
│   ├── booking_distribution.png
│   ├── confusion_matrix.png
│   └── feature_importance.png
│
├── task/
│   ├── Lounge Eligibility Lookup Template.xlsx
│   ├── British Airways Summer Schedule Dataset.xlsx
│   └── TASK1_EXPLANATION.md
│
└── presentation/
    └── British_Airways_Presentation.pptx
```

---

# 💡 Business Recommendations

- Prioritize marketing campaigns based on booking origin.
- Optimize promotional offers for high-value routes.
- Use flight duration and trip characteristics to improve booking predictions.
- Apply the lounge eligibility framework to estimate passenger demand for future flight schedules.

---

# 📚 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Machine Learning
- Random Forest Classification
- Model Evaluation
- Feature Importance Analysis
- Business Analytics
- Data Visualization

---

# ⚠️ Disclaimer

This project was completed as part of the **British Airways Data Science Virtual Experience Program** on **Forage**.

The datasets and business scenarios were provided by the program. The analysis, implementation, and documentation in this repository are my own work and are shared for educational and portfolio purposes.

---

<div align="center">

## 👨‍💻 Author

### Sanskaar Deb

**Aspiring Data Scientist**

⭐ If you found this project useful, please consider giving it a star.

</div>