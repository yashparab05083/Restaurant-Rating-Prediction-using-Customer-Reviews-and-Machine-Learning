# Restaurant Rating Prediction & Review Intelligence

## 📌 Project Overview
This project focuses on analyzing restaurant reviews and metadata to understand the key factors that influence customer ratings and to build a machine learning model capable of predicting restaurant ratings. The solution combines exploratory data analysis, statistical testing, natural language processing (NLP), and regression-based machine learning to generate actionable business insights.

The project is designed with a real-world mindset, where raw inputs such as reviews, pricing, and engagement metrics can be transformed into meaningful features and used to estimate expected customer ratings.

---

## 🎯 Problem Statement
Restaurant ratings are influenced by multiple factors such as pricing, customer sentiment, and engagement, but these relationships are not always clearly understood. The objective of this project is to identify the drivers of restaurant ratings and build a predictive model that can accurately estimate ratings to support data-driven decision-making.

---

## 🧠 Key Objectives
- Understand patterns and trends in restaurant ratings through EDA  
- Validate assumptions using statistical hypothesis testing  
- Engineer meaningful features from structured and unstructured data  
- Build and compare multiple regression models  
- Select the best-performing model and make it deployment-ready  

---

## 📂 Dataset Description
The project uses restaurant metadata and customer review data containing information such as:
- Restaurant cost per person  
- Customer ratings  
- Review text  
- Review timestamps  
- Engagement indicators (pictures, review activity)

---

## 🔍 Exploratory Data Analysis
- Analyzed rating distributions and customer sentiment trends  
- Studied the relationship between pricing and ratings  
- Evaluated the impact of engagement features such as pictures and review volume  
- Performed time-based analysis to observe review trends  

---

## 📊 Statistical Analysis
- Formulated hypotheses based on EDA observations  
- Applied One-Way ANOVA to test rating differences across cost categories  
- Statistically validated key insights using p-values  

---

## ⚙️ Feature Engineering & NLP
- Handled missing values and removed duplicates  
- Created interpretable features such as:
  - Review length  
  - Presence of pictures  
  - Log-transformed cost  
- Cleaned and normalized review text using NLP techniques  
- Applied TF-IDF vectorization to convert text into numerical features  

---

## 🤖 Machine Learning Models
The following regression models were trained and evaluated:
- Linear Regression (baseline)
- Random Forest Regressor
- Gradient Boosting Regressor

### Evaluation Metrics
- Mean Absolute Error (MAE)  
- Root Mean Squared Error (RMSE)  
- R² Score  
- Cross-validation for robustness  

**Gradient Boosting Regressor** was selected as the final model due to superior performance across all metrics.

---

## 🚀 Model Deployment Readiness
- The best-performing model was saved using `joblib`  
- The model was reloaded and tested on unseen data as a sanity check  
- Feature consistency was validated using `feature_names_in_`  
- The workflow is designed to be integrated into an automated ML pipeline for real-world usage  

---

## 💼 Business Impact
- Helps restaurant owners understand factors affecting customer ratings  
- Enables prediction of expected ratings based on pricing and engagement  
- Supports proactive decision-making rather than reactive analysis  
- Can be integrated into dashboards, APIs, or web applications  

---

## 🛠️ Tools & Technologies
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- NLP (Text preprocessing, TF-IDF)  
- Statistical Testing (ANOVA)  

---

## 🔮 Future Enhancements
- Implement end-to-end ML pipelines for automated preprocessing  
- Integrate SHAP or LIME for model explainability  
- Deploy the model as a web application or REST API  
- Extend analysis with advanced NLP techniques  

---

## 📌 Conclusion
This project demonstrates a complete data science lifecycle—from raw data exploration and statistical validation to machine learning modeling and deployment readiness. It highlights how combining NLP, regression modeling, and business reasoning can create practical and scalable solutions for real-world decision-making.

---

## 👤 Author
**YASH PARAB**  
