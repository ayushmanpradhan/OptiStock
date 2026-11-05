# 📦 Inventory Management – Stock Risk Prediction

An end-to-end Machine Learning project that predicts inventory stock status — **Stockout or Overstock** — using historical inventory-related features. The project includes data analysis, preprocessing, model training, evaluation, and an interactive Streamlit web application.

## 🚀 Live Application

**[Launch Inventory Stock Risk Prediction App](https://p714-inventory-management.streamlit.app/)**

## 📌 Project Overview

Effective inventory management is important for businesses to avoid excess inventory and product shortages.

This project uses Machine Learning classification techniques to predict whether an inventory item is likely to experience:

- **Stockout:** Inventory may become insufficient to meet demand.
- **Overstock:** Inventory levels may exceed demand.

Users can enter inventory details through an interactive Streamlit application and receive a predicted stock status.

## 🎯 Project Objectives

- Analyze inventory data using Exploratory Data Analysis (EDA).
- Identify patterns and relationships among inventory features.
- Perform data preprocessing and feature encoding.
- Train and compare multiple Machine Learning classification models.
- Optimize model performance using GridSearchCV.
- Deploy the trained model using Streamlit.

## 📊 Dataset Information

The project uses a Stock Risk Prediction Dataset containing:

- **Total Records:** 5,000
- **Total Features:** 10 input features
- **Target Variable:** `stock_status`
- **Problem Type:** Binary Classification

### Input Features

| Feature | Description |
|---|---|
| `current_stock` | Current available inventory |
| `avg_daily_demand` | Average daily product demand |
| `lead_time_days` | Supplier delivery lead time |
| `reorder_point` | Inventory reorder threshold |
| `sales_last_30_days` | Sales during the last 30 days |
| `stock_turnover_ratio` | Inventory turnover ratio |
| `forecast_error` | Difference between forecast and actual demand |
| `season` | Seasonal category |
| `item_category` | Product category |
| `supplier_reliability` | Supplier reliability level |

### Target Variable

`stock_status`

- `stockout`
- `overstock`

## 🔍 Exploratory Data Analysis (EDA)

The dataset was explored to understand its structure, distributions, and relationships.

EDA activities included:

- Dataset shape and information analysis
- Missing value and duplicate checks
- Descriptive statistical analysis
- Univariate and categorical feature analysis
- Distribution plots and boxplots
- Correlation heatmap
- Outlier identification

Identified outliers were retained because they could represent genuine inventory conditions.

## ⚙️ Data Preprocessing

The following preprocessing techniques were applied:

- Ordinal Encoding for categorical input features.
- Label Encoding for the target variable.
- Stratified train-test split (70:30).
- StandardScaler for numerical features.
- Class balancing using `class_weight='balanced'`.

## 🤖 Machine Learning Models

The following classification algorithms were trained and compared:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Support Vector Classifier (SVC)

### Hyperparameter Tuning

GridSearchCV with 5-fold cross-validation was used to optimize the Logistic Regression model.

The selected model was saved for deployment using Joblib.

## 📈 Model Evaluation

The tuned Logistic Regression model reported the following test-set results:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 99.60% |
| Stockout Precision | 95.80% |
| Stockout Recall | 100.00% |
| Stockout F1-Score | 97.86% |

The high stockout recall indicates that the model correctly identified all stockout cases in the reported test set.

*Note: These are the notebook's reported results. Further validation with leakage-free preprocessing and independent data is recommended before real-world business use.*

## 🖥️ Streamlit Application

The project is deployed as an interactive web application using Streamlit.

### Application Features

- Enter numerical inventory information.
- Select seasonal and product-related categories.
- Predict inventory stock status.
- View whether the predicted result is Stockout Risk or Overstock.

🔗 **Live Demo:** https://p714-inventory-management.streamlit.app/

## 🛠️ Technologies Used

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Optimization | GridSearchCV |
| Model Serialization | Joblib |
| Web Application | Streamlit |

## 📁 Project Structure

```text
P714-Inventory-Management/
│
├── app.py
├── model.pkl
├── ordinal_encoder.pkl
├── label_encoder.pkl
├── requirements.txt
├── Inventory_Management.ipynb
└── README.md
```

## 💻 Run Locally

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
```

### 2. Navigate to the project directory

```bash
cd P714-Inventory-Management
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
streamlit run app.py
```

The application will open in your browser.

## 🔮 Future Improvements

- Improve model validation with leakage-free preprocessing pipelines.
- Add prediction probability and confidence information.
- Integrate real-time inventory data.
- Develop inventory monitoring dashboards.
- Explore demand forecasting and automated reorder recommendations.

## 👨‍💻 Project Information

**Project:** P714 – Inventory Management / Stock Risk Prediction  
**Domain:** Data Science & Machine Learning  
**Project Type:** End-to-End Machine Learning Classification  
**Deployment:** Streamlit Community Cloud

---

⭐ If you find this project interesting, feel free to explore the repository and try the live application.