README.md
# 🚗 Employee Turnover Prediction — Salifort Motors

### 📘 Project Overview
This project analyzes employee data to predict turnover for **Salifort Motors**, a company facing high employee attrition rates.  
The goal is to identify key factors influencing employee departures and provide data-driven recommendations to improve retention.

---

### 📊 Dataset
The dataset contains **15,000 rows** and **10 columns** with employee-related variables:

| Variable | Description |
|-----------|--------------|
| satisfaction_level | Employee satisfaction (0–1) |
| last_evaluation | Last performance score (0–1) |
| number_project | Number of projects |
| average_monthly_hours | Average work hours per month |
| time_spend_company | Tenure in years |
| work_accident | Whether employee had a workplace accident |
| promotion_last_5years | Promotion history |
| department | Department name |
| salary | Salary level (`low`, `medium`, `high`) |
| left | Target variable (1 = left, 0 = stayed) |

**Source:** [Kaggle HR Dataset](https://www.kaggle.com/datasets/giripujar/hr-analytics)

---

### 🔍 Exploratory Data Analysis (EDA)
EDA steps included:
- Exploring relationships between satisfaction, workload, and turnover  
- Detecting missing values and outliers  
- Visualizing departmental trends and satisfaction levels  

**Key observations:**
- Employees with **low satisfaction** or **high workload** were more likely to leave  
- Longer tenure (>5 years) correlated with higher turnover  
- **Salary** and **promotions** strongly influenced retention  

---

### 🤖 Model Building

#### Logistic Regression
- **Accuracy:** 83.35%  
- **ROC-AUC:** 0.83  
- Shows that satisfaction and hours are the strongest predictors of attrition.

#### Random Forest (Best Model)
- **Accuracy:** 98.44%  
- **ROC-AUC:** 0.98  
- Outstanding predictive power; captures complex interactions between variables.

---

### 📈 Key Insights
- Low satisfaction and long work hours → high turnover risk  
- Promotions and fair pay → strong retention motivators  
- Workload balance and recognition → boost employee morale  

---

### 🧭 Recommendations
1. Implement a **work-life balance program** to reduce burnout  
2. Conduct **annual satisfaction surveys**  
3. Expand **promotion opportunities** for top performers  
4. Review **salary competitiveness** across departments  

---

### 🛠️ Tools & Technologies
| Category | Tools |
|-----------|-------|
| Programming | Python, Jupyter Notebook |
| Libraries | pandas, NumPy, Matplotlib, Seaborn, scikit-learn |
| Visualization | Seaborn, Matplotlib |
| ML Models | Logistic Regression, Random Forest |

---

### 📄 Documents
- 🧠 [PACE Strategy Document](./PACE_Strategy.pdf)  
- 📋 [Executive Summary](./Executive_Summary.pdf)  
- 💻 [Jupyter Notebook](./Salifort_Motors_Capstone.ipynb)

---

### 🧩 Next Steps
- Explore **XGBoost** and **SHAP** for feature explainability  
- Deploy the model using **Streamlit** or **FastAPI**  
- Build a **dashboard** in Tableau or Power BI  

---

### 👤 Author
**Idriss Kargbo**  
📫 [LinkedIn Profile (add link here)]  
🔗 [GitHub: Ialuma](https://github.com/Ialuma)
Updated project README to final version
