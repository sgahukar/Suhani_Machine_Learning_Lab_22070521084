# 🌾 Area Wise Crop Production Prediction using Machine Learning

## 📘 Overview
This project focuses on analyzing and predicting **crop production across different states and districts in India** using machine learning techniques. The goal is to help farmers, policymakers, and researchers understand agricultural patterns, identify yield trends, and make data-driven decisions to improve productivity.

The project includes **data preprocessing, exploratory data analysis (EDA), model building (Simple & Multiple Linear Regression)**, and an **interactive Streamlit dashboard** for visualization.

---

## 🎯 Objectives
- To identify key factors affecting crop production.  
- To analyze area-wise crop production trends.  
- To develop predictive models using machine learning.  
- To visualize agricultural insights through an interactive dashboard.

---

## 🧩 Dataset
- **Source:** [India Data Portal – Area, Production & Yield (APY)](https://indiadataportal.com/p/area-production-yield-apy)  
- **Description:** The dataset contains information on area, production, and yield of various crops across Indian states and districts.  
- **Format:** CSV  
- **Example Columns:**
  - State Name  
  - District Name  
  - Crop  
  - Season  
  - Area (in hectares)  
  - Production (in tonnes)

---

## ⚙️ Technologies and Platforms Used
- **Programming Language:** Python  
- **Libraries:** pandas, numpy, matplotlib, seaborn, plotly, scikit-learn, streamlit  
- **Tools:** Jupyter Notebook, VS Code  
- **Dashboard Framework:** Streamlit  
- **Version Control:** Git & GitHub  

---

## 🧠 Machine Learning Models Implemented
1. **Simple Linear Regression** – To analyze the relationship between area and production.  
2. **Multiple Linear Regression** – To predict crop production considering multiple influencing factors.

---

## 📊 Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing  
- Handling missing values  
- Identifying trends and outliers  
- Visualization using heatmaps, bar charts, and scatter plots  

---

## 💻 Implementation Steps
1. **Identify and Load Dataset** – Read and clean the dataset using Pandas.  
2. **Perform EDA** – Explore patterns and visualize distributions.  
3. **Apply Simple Linear Regression** – Model single-variable relationships.  
4. **Apply Multiple Linear Regression** – Use multiple features for prediction.  
5. **Evaluate Models** – Compare performance using R² and RMSE metrics.  
6. **Deploy Dashboard** – Build an interactive dashboard using Streamlit.

---

## 🚀 Streamlit Dashboard
**Features:**
- State-wise data filtering  
- Interactive crop production charts  
- Yearly trend comparison  
- Dynamic data visualization  

To run the dashboard locally:
```bash
streamlit run app.py
```

--- 

## 🔍 Results
- The **multiple linear regression model** gave better accuracy compared to the simple model.  
- The analysis revealed clear **seasonal and regional variations** in crop production.  

---

## 🔮 Future Scope
- Integrate with **real-time data APIs**.  
- Add **weather and soil data** for improved predictions.  
- Implement **Flask or Django web app** for deployment.  
- Explore **advanced ML models** like Random Forest, XGBoost, or Neural Networks.  
- Extend to **predict market prices** for different crops.

---

## 🏁 Conclusion
This project successfully demonstrates how **machine learning** can be applied in agriculture to analyze and predict crop production trends.  
The insights gained can help in **decision-making, planning, and optimizing agricultural resources**.

---

## 🤝 Contributors
- **Suhani Gahukar**  