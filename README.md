# 📦 OptiStock – Intelligent Inventory Management & Stock Risk Prediction

**OptiStock** is a Machine Learning-powered inventory management application designed to predict inventory stock conditions and identify potential stockout and overstock risks. It uses historical inventory-related features and classification algorithms to support smarter, data-driven inventory decisions.

The application is built using Python and Scikit-learn and deployed through Streamlit.

## 🚀 Live Application

**[Launch OptiStock](https://p714-inventory-management.streamlit.app/)**

## 🎯 Project Objective

The primary objective of OptiStock is to develop a predictive system that classifies inventory conditions into two categories:

- **Stockout:** Identifies inventory that may become insufficient to meet expected demand.
- **Overstock:** Identifies inventory that may exceed expected demand.

The project demonstrates how Machine Learning can be applied to inventory data to support inventory risk identification and decision-making.

## ✨ Key Features

- Inventory stock condition prediction.
- Identification of potential stockout and overstock risks.
- Interactive Streamlit interface.
- Data preprocessing and categorical encoding.
- Comparison of multiple Machine Learning classification algorithms.
- Hyperparameter tuning using GridSearchCV.
- Model evaluation using classification metrics.
- 5-fold cross-validation.
- Optimized Logistic Regression model deployment.

## 🛠️ Technologies & Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Optimization | GridSearchCV |
| Model Persistence | Joblib |
| Web Framework | Streamlit |
| Development Environment | Jupyter Notebook |

## 📊 Dataset Overview

The dataset used for this project contains:

- **Total Records:** 5,000
- **Total Features:** 11
- **Problem Type:** Binary Classification
- **Target Variable:** `stock_status`

The dataset includes inventory-related numerical and categorical features.

### Feature Description

| Feature | Description |
|---|---|
| current_stock | Available inventory quantity |
| avg_daily_demand | Average daily product demand |
| lead_time_days | Supplier delivery lead time |
| reorder_point | Inventory reorder threshold |
| sales_last_30_days | Sales quantity over the last 30 days |
| stock_turnover_ratio | Inventory turnover ratio |
| forecast_error | Difference in demand forecasting |
| season | Seasonal classification |
| item_category | Product category |
| supplier_reliability | Supplier reliability level |
| stock_status | Target classification |

## 🔍 Project Workflow

### 1. Data Loading & Understanding
- Loaded the inventory dataset.
- Examined dataset dimensions and data types.
- Analyzed feature distributions and target variable.

### 2. Exploratory Data Analysis (EDA)
- Analyzed numerical and categorical features.
- Studied inventory patterns and distributions.
- Explored relationships between features and stock conditions.
- Visualized relevant patterns using Matplotlib and Seaborn.

### 3. Data Preprocessing
- Prepared the dataset for Machine Learning.
- Encoded categorical variables using Ordinal Encoding.
- Prepared the target variable using Label Encoding.
- Separated input features and target variable.

### 4. Model Development

Implemented and compared the following classification algorithms:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Support Vector Classifier (SVC)

### 5. Hyperparameter Tuning
- Applied GridSearchCV to optimize Logistic Regression.
- Used 5-fold cross-validation.
- Compared model performance to identify the best-performing configuration.

### 6. Model Evaluation
Evaluated the models using:
- Accuracy
- Precision
- Recall
- F1-score
- Classification Report
- Confusion Matrix

### 7. Model Deployment
- Saved the trained model using Joblib.
- Saved the preprocessing encoders.
- Developed an interactive Streamlit application.
- Deployed the application using Streamlit Community Cloud.

## 📈 Model Performance

The following results were obtained during model comparison:

| Machine Learning Model | Accuracy |
|---|---:|
| Logistic Regression | 98.20% |
| Decision Tree | 99.20% |
| Random Forest | 99.27% |
| Support Vector Classifier | 98.87% |
| Tuned Logistic Regression | **99.60%** |

### Best Performing Model

**Tuned Logistic Regression**

Reported evaluation metrics:

| Metric | Score |
|---|---:|
| Accuracy | 99.60% |
| Precision | 95.80% |
| Recall | 100% |
| F1-Score | 97.86% |

The tuned Logistic Regression model was selected for deployment based on the evaluation results.

## 🖥️ Application Interface

OptiStock provides an interactive interface where users can enter inventory details, including:

- Current stock
- Average daily demand
- Lead time
- Reorder point
- Recent sales
- Stock turnover ratio
- Forecast error
- Season
- Item category
- Supplier reliability

After entering the details, users can generate a prediction to identify the inventory stock condition.

## 📂 Project Structure

```text
OptiStock/
│
├── app.py
├── Inventory_Management.ipynb
│
├── model.pkl
├── ordinal_encoder.pkl
├── label_encoder.pkl
│
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Usage

Follow these steps to run OptiStock locally.

### 1. Clone the Repository

```bash
git clone https://github.com/ayushmanpradhan/OptiStock.git
```

### 2. Navigate to the Project Directory

```bash
cd OptiStock
```

### 3. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
streamlit run app.py
```

The application will open in your default browser.

## 🌐 Deployment

OptiStock is deployed using **Streamlit Community Cloud**.

- **Live Application:** https://p714-inventory-management.streamlit.app/
- **GitHub Repository:** https://github.com/ayushmanpradhan/OptiStock

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Exploratory Data Analysis and data preprocessing.
- Feature encoding and preparation.
- Building and comparing classification models.
- Hyperparameter optimization using GridSearchCV.
- Evaluating models using classification metrics.
- Saving and deploying Machine Learning models.
- Building interactive applications using Streamlit.

## 👨‍💻 Author

**Ayushman Pradhan**

B.Tech – Computer Science Engineering (AI & ML)

- **GitHub:** [ayushmanpradhan](https://github.com/ayushmanpradhan)
- **LinkedIn:** [Ayushman Pradhan](https://www.linkedin.com/)

---

⭐ If you find this project interesting, consider giving the repository a star!

*OptiStock – Smarter Inventory Decisions Through Machine Learning.*
