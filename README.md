# 🛒 E-Commerce Behavioral Analysis & Purchase Prediction

## 📌 Overview
This project explores whether **repeated web interactions increase the likelihood of completing an e-commerce purchase**. Using an event-based dataset from an online electronics store, the analysis focuses on **consumer behavior patterns**, **statistical relationships**, and **predictive modeling** to support business decision-making and customer segmentation.

The project emphasizes **interpretability, scalability, and real-world application**, particularly for small- to medium-sized enterprises (SMEs).

---

## 🎯 Objectives
- Determine if repeated user interactions (views, carts) are associated with purchase outcomes  
- Quantify behavioral patterns using statistical testing  
- Develop a predictive model to estimate purchase likelihood  
- Enable **consumer segmentation** for business intervention strategies  
- Provide a **decision support system (DSS)** via a Tableau dashboard  

---

## 📊 Dataset
- **Source:** REES46 Marketing Platform (Kaggle)  
- **Domain:** E-commerce consumer electronics  
- **Structure:** Event-based transaction logs
- Note that the data files are too large for complete upload

### Key Events
- `view`  
- `cart`  
- `purchase`  

### Key Characteristics
- User-product level interaction data  
- Highly imbalanced (~4.4% conversion rate)  
- Hierarchical product categories (`category_code`)  

---

## 🧠 Methodology

### 1. Data Preparation
- Split `category_code` into:
  - category  
  - sub-category  
  - device  
- Handled null values using categorical imputation  
- Aggregated user-product interactions  
- Applied **log transformation (`log1p`)** to interaction counts  

---

### 2. Statistical Analysis
**Chi-Squared Test of Independence**
- Tested association between:
  - Repeated views → purchase  
  - Repeated carts → purchase  

**Metrics:**
- P-value  
- Cramér’s V  

---

### 3. Predictive Modeling
**Model:** Logistic Regression (Supervised Classification)

**Pipeline:**
- StandardScaler for numeric features  
- Binary/categorical passthrough  
- `class_weight="balanced"` to handle class imbalance  
- VIF for multicollinearity detection  

**Evaluation Metrics:**
- Recall (primary)  
- ROC-AUC  

---

## 🔍 Key Findings
- Repeated views show a **moderate association** with purchase  
- Repeated cart interactions indicate **high intent despite lower frequency**  
- The **cart stage is a key friction point** in conversion  
- Model performance:
  - **Recall:** ~94%  
  - **ROC-AUC:** ~0.96  

---

## 📈 Dashboard (DSS)
A Tableau dashboard was developed to support decision-making.

### Features:
- **Top Candidates:** High-probability purchasers  
- **Web Interaction Overview:** Conversion and engagement metrics  
- **Model Evaluation:** ROC curve and classification performance  
- **Interactive Filtering:** Explore behavior by category  

---

## 💡 Business Recommendations

### 1. Abandoned Cart Email Reminders
- Target high-intent users who did not convert  
- Low-cost intervention  
- Suitable for A/B testing  

---

### 2. In-Transaction Product Suggestions
- Recommend products based on interaction behavior  
- Improve personalization and conversion  
- Enhances behavioral data for future modeling  

---

## ⚙️ Tech Stack
- Python (Jupyter Notebook)
  - Pandas  
  - NumPy  
  - SciPy  
  - Scikit-learn  
  - Statsmodels  
  - Matplotlib  

- Tableau Public (Dashboard)

---

## 🧠 Key Concepts
- Behavioral aggregation (time-agnostic modeling)  
- Class imbalance handling  
- Feature engineering  
- Consumer segmentation  
- Model interpretability  

---

## 🚀 Future Work
- Expand behavioral features (click patterns, dwell time)  
- Add time-aware features (recency, frequency)  
- Explore advanced models (e.g., gradient boosting, deep learning)  
- Integrate A/B testing feedback loops  

---

## 📂 Project Structure