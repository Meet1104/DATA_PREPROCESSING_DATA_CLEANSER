# 🧹 Data Cleanser Project (Healthcare Dataset)

## 📌 Project Overview
This project focuses on **data preprocessing and feature engineering** using a synthetic healthcare dataset. The goal is to clean the dataset by handling **missing values** and **outliers**, making it suitable for machine learning applications.

---

## 🎯 Objective
- Handle missing values using multiple imputation techniques  
- Detect and treat outliers using statistical methods  
- Prepare a clean, ML-ready dataset  
- Compare different preprocessing techniques  

---

## 📂 Dataset Description

The dataset contains patient health records with the following features:

| Feature | Description |
|--------|------------|
| patient_id | Unique ID |
| age | Age of patient |
| gender | Male / Female |
| region | Geographic region |
| bmi | Body Mass Index |
| blood_pressure | Blood pressure level |
| cholesterol | Cholesterol level |
| glucose | Glucose level |
| disease_risk | Target variable (0 = Low, 1 = High) |

---

## ⚙️ Technologies Used
- Python 🐍  
- Pandas  
- NumPy  
- Scikit-learn  
- SciPy  
- Google Colab  

---

## 🧪 Part A: Handling Missing Values

### ✔ Techniques Used:
- Simple Imputer (Mean / Most Frequent)
- Most Frequent Imputation
- Missing Indicator + Random Sampling
- KNN Imputer
- MICE (Iterative Imputer)

### 📌 Outcome:
- All missing values were successfully handled  
- Data distribution preserved using advanced methods  

---

## 📊 Part B: Handling Outliers

### ✔ Techniques Used:
- Z-score Method
- IQR Method
- Percentile Method
- Winsorization

### 📌 Outcome:
- Extreme values identified and treated  
- Winsorization preserved dataset size  

---

## 🧾 Part C: Final Dataset

### ✔ Results:
- No missing values  
- Outliers handled  
- Clean and consistent dataset  
