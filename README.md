# UC05 – Telecom Customer Plan Fit and Retention Analysis

## NovaLink Mobile | Customer Churn Prediction, Data Usage Forecasting & Customer Segmentation

---

## 1. Project Overview

The **Telecom Customer Plan Fit and Retention Analysis** project focuses on analyzing customer behavior, identifying customers at risk of churn, forecasting future data usage, and understanding customer segments to support better telecom business decisions.

The project is based on a business scenario involving **NovaLink Mobile**, a telecommunications service provider. The company wants to improve customer retention, understand customer usage patterns, and identify whether customers are using suitable telecom plans.

The solution combines data engineering, SQL-based analysis, exploratory data analysis (EDA), statistical analysis, machine learning, deep learning, and customer segmentation.

The project addresses three major analytical problems:

1. **Customer Churn Classification:** Predict whether a customer is likely to churn within the next 30 days.
2. **Data Usage Regression:** Estimate the customer's data consumption for the next month.
3. **Customer Segmentation:** Group customers based on their behavior and usage characteristics to support targeted business strategies.

An additional business objective is to prioritize customer retention activities within a limited operational review capacity of **8% of the customer base**.

---

## 2. Business Problem

Telecommunication companies face several challenges in managing their customer base:

- Customers may discontinue services due to dissatisfaction, poor service experience, or unsuitable plans.
- Customers may consume significantly more or less data than their current plans provide.
- Identifying customers who are likely to churn before they leave is difficult.
- Contacting every customer for retention purposes is expensive and operationally inefficient.
- Different customer groups require different retention and plan-recommendation strategies.

NovaLink Mobile requires a data-driven approach to understand these problems and support proactive decision-making.

### Business Questions

The project attempts to answer the following questions:

- Which customers are more likely to churn in the next 30 days?
- What customer attributes and usage patterns are associated with churn?
- How accurately can next-month data usage be predicted?
- Which customers may be underusing or exceeding their available data allowances?
- Can customers be grouped into meaningful behavioral segments?
- How can the company prioritize retention activities when only 8% of customers can be reviewed?
- How can analytical results support better customer retention and telecom plan recommendations?

---

## 3. Project Objectives

The major objectives are:

1. Load and inspect the provided telecom customer dataset.
2. Clean and validate customer records while preserving the original raw data.
3. Perform exploratory data analysis to understand customer behavior and data distributions.
4. Use SQL queries to retrieve, filter, group, and summarize customer information.
5. Identify important patterns and relationships among customer attributes.
6. Prepare features for classification, regression, and clustering tasks.
7. Develop and compare machine learning and deep learning models for churn prediction.
8. Develop regression models to forecast next-month data usage.
9. Apply customer segmentation to identify groups with similar characteristics.
10. Evaluate model performance using appropriate classification and regression metrics.
11. Apply an 8% review-capacity constraint to prioritize high-risk customers.
12. Translate analytical findings into practical business recommendations.

---

## 4. Team Information

**Team Name:** HUB-B2

### Team Members

| S. No. | Team Member |
|---:|---|
| 1 | Madhu Kunchala |
| 2 | Suman Srinivas |
| 3 | Manda Lohitha |
| 4 | Veerapaneni Sreya Angelin |
| 5 | Mohammad Arfan |

---

## 5. Dataset Description

### Dataset Details

| Attribute | Description |
|---|---|
| Business | NovaLink Mobile |
| Dataset file | `UC05_Telecom_Plan_Fit_Unclean_600k.jsonl` |
| Original records | 600,000 |
| Number of fields | 20 |
| Data format | JSON Lines (JSONL) |
| Coverage period | January–December 2025 |
| Primary analytical tasks | Classification, regression, clustering |

The dataset contains telecom customer information, service usage characteristics, and business-related attributes required to analyze churn and data consumption.

### Prediction Targets

**1. Churn Classification Target**

`churn_next_30d`

This target represents whether a customer is expected to churn within the next 30 days.

**2. Data Usage Regression Target**

`next_month_data_gb`

This target represents the customer's data consumption in the following month, measured in gigabytes.

The two targets support separate supervised learning problems.

### Data Preparation Considerations

The original dataset is retained separately from the cleaned data to preserve data traceability.

The cleaning process includes:

- Inspecting the dataset structure and data types.
- Checking missing and invalid values.
- Identifying and removing exact duplicate records.
- Validating target labels.
- Checking numeric values and expected ranges.
- Correcting or handling invalid data values.
- Preventing customer identifiers and target outcomes from becoming model input features.

A total of **7,200 exact duplicate records** were identified and removed from the original 600,000 records.

The remaining dataset contains 592,800 records before any additional task-specific exclusions or filtering.

Invalid observations are handled carefully: only the affected values are set to missing where appropriate rather than unnecessarily discarding entire customer records.

---

## 6. Project Workflow and Methodology

The project follows a structured analytical workflow.

### 6.1 Data Ingestion

The original telecom dataset is provided in JSON Lines format.

The ingestion process involves:

- Loading the JSONL file.
- Inspecting record structure and available fields.
- Understanding data types and the meaning of important variables.
- Checking record counts and dataset consistency.
- Preparing the data for further analysis.

### 6.2 Data Cleaning and Validation

Data cleaning is performed to improve the reliability of subsequent analysis and model development.

Key activities include:

- Duplicate identification and removal.
- Missing-value analysis.
- Data type validation.
- Numeric range validation.
- Target-label validation.
- Handling invalid values.
- Separating identifiers and prediction targets from model features.

The original raw dataset is preserved, while cleaned data is used for analytical tasks.

### 6.3 SQL-Based Analysis

SQL is used to practice structured data retrieval and business-oriented analysis.

The SQL analysis covers:

- Selecting required customer attributes.
- Filtering customer records.
- Grouping customers by relevant categories.
- Aggregating usage and customer statistics.
- Summarizing customer characteristics.
- Exploring business patterns through queries.

This provides an additional way to investigate the dataset beyond Python-based analysis.

### 6.4 Exploratory Data Analysis (EDA)

EDA is performed to understand the structure, distribution, and relationships within the telecom dataset.

The analysis includes:

- Dataset dimensions and data types.
- Missing-value distribution.
- Duplicate-record inspection.
- Descriptive statistics.
- Numerical feature distributions.
- Categorical feature distributions.
- Customer churn patterns.
- Data usage patterns.
- Relationships between customer attributes.
- Correlation analysis.
- Visual exploration of relevant business indicators.

EDA helps identify important patterns and potential issues before model development.

### 6.5 Feature Engineering and Preprocessing

Feature engineering prepares the available customer attributes for machine learning.

The preprocessing workflow includes:

- Selecting relevant model features.
- Excluding customer identifiers.
- Excluding prediction targets from input features.
- Encoding categorical variables.
- Preparing numerical features.
- Handling missing values.
- Creating task-specific feature matrices.

Separate feature preparation is performed for churn classification, data usage regression, and customer segmentation.

---

## 7. Time-Based Model Development Strategy

The project uses chronological data splitting to reflect a realistic business forecasting scenario.

| Dataset Split | Period | Purpose |
|---|---|---|
| Training | January–August 2025 | Model learning |
| Validation | September–October 2025 | Model selection and tuning |
| Testing | November–December 2025 | Final performance evaluation |

### Why Chronological Splitting?

Telecom customer behavior changes over time.

Using earlier months for training and later months for validation and testing helps evaluate how models perform on future periods.

This approach also reduces the risk of using future information to predict past outcomes.

The validation dataset is used for model comparison and selection, while the test dataset is reserved for final evaluation.

---

## 8. Customer Churn Classification

### Objective

The classification task predicts whether a customer is likely to churn within the next 30 days.

The target variable is:

`churn_next_30d`

This is a binary classification problem.

### Model Development

Multiple classification approaches are explored and evaluated, including traditional machine learning and neural network-based methods.

The model development process involves:

1. Preparing the classification target.
2. Selecting relevant customer features.
3. Encoding and preprocessing input variables.
4. Training candidate classification models.
5. Evaluating performance on validation data.
6. Comparing models using appropriate metrics.
7. Selecting the model based on predictive performance and business requirements.
8. Evaluating the selected model on the test dataset.

### Selected Model: Wider Multi-Layer Perceptron (MLP)

The Wider MLP model was selected for the churn classification task.

The selected model is represented in the notebook by:

`mlp_churn_wide`

### Test Results

| Evaluation Metric | Test Result |
|---|---:|
| Accuracy | 70.15% |
| Recall | 64.74% |
| PR-AUC | 41.09% |

### Metric Interpretation

- **Accuracy:** Measures the overall proportion of correct predictions.
- **Recall:** Measures the proportion of actual churn customers identified by the model.
- **PR-AUC:** Evaluates the trade-off between precision and recall, particularly useful when churn and non-churn classes are imbalanced.

### Business Relevance

Churn prediction helps the company identify customers who may require retention attention.

However, model selection is not based only on accuracy. The company also needs to consider how many customers can realistically be reviewed by its retention team.

This leads to the 8% review-capacity strategy described later.

---

## 9. Next-Month Data Usage Regression

### Objective

The regression task estimates how much data a customer is expected to consume during the following month.

The target variable is:

`next_month_data_gb`

This is a supervised regression problem.

### Model Development

The project explores regression approaches to estimate customer data consumption.

The workflow includes:

1. Preparing the regression target.
2. Selecting relevant input features.
3. Preprocessing numerical and categorical variables.
4. Training regression models.
5. Comparing prediction errors.
6. Evaluating model performance using regression metrics.
7. Selecting the best-performing model.

### Models Evaluated

- Linear Regression
- Random Forest Regression

### Selected Model: Random Forest Regression

The Random Forest Regression model was selected for next-month data usage prediction.

The trained model is represented by:

`rf_reg_model`

### Test Results

| Evaluation Metric | Test Result |
|---|---:|
| MAE | 4.2888 GB |
| RMSE | 7.9840 GB |
| R² Score | 0.9532 |

### Metric Interpretation

- **MAE:** Measures the average absolute difference between actual and predicted data usage.
- **RMSE:** Measures prediction error while giving greater weight to larger errors.
- **R² Score:** Measures how much of the variation in the target variable is explained by the model.

The R² score of 0.9532 indicates that the selected regression model explains approximately 95.32% of the variation in the test target under the evaluated setup.

### Business Relevance

Usage prediction can help NovaLink Mobile understand customer consumption patterns and identify potential mismatches between customer usage and available plan allowances.

It can support:

- Identifying customers approaching their data limits.
- Identifying customers likely to exceed their allowances.
- Identifying customers who consistently use less data than their plans provide.
- Supporting data-driven plan recommendations.

---

## 10. Customer Segmentation

### Objective

Customer segmentation groups customers with similar characteristics and behavior.

Unlike classification and regression, clustering is an unsupervised learning task. It does not require a predefined target label.

### Approach

The project explores K-Means clustering to identify customer groups using selected customer attributes and usage characteristics.

The segmentation workflow includes:

1. Selecting relevant customer attributes.
2. Preparing numerical features.
3. Scaling features where appropriate.
4. Applying K-Means clustering.
5. Assigning customers to clusters.
6. Examining cluster characteristics.
7. Interpreting the resulting customer groups.

### Business Relevance

Segmentation helps the company understand that customers do not all have the same needs.

Different customer groups may require different approaches to:

- Retention campaigns.
- Data plan recommendations.
- Customer engagement.
- Usage monitoring.
- Service improvement.

Cluster assignments should be interpreted using their actual feature profiles rather than assuming that every cluster has a predefined business meaning.

---

## 11. Customer Review Capacity and Churn Prioritization

### Business Constraint

NovaLink Mobile has limited resources for contacting customers.

The project considers an operational constraint under which the retention team can review only **8% of the customer base**.

This means the company cannot contact every customer predicted to churn.

### Risk-Based Prioritization

The churn model's predicted probabilities can be used to rank customers from highest to lowest predicted churn risk.

The prioritization process is:

1. Generate churn probabilities for customers.
2. Rank customers by predicted churn probability.
3. Determine the maximum review capacity using the 8% constraint.
4. Select the highest-risk customers within that capacity.
5. Prioritize those customers for retention review.

### Why This Matters

A model that identifies many potential churn customers is not automatically the best operational solution.

The company must also consider the number of customers its retention team can realistically contact.

Risk ranking helps convert model predictions into a practical customer review queue.

### Business Cost Considerations

The project also considers the different consequences of retention decisions:

- Missing a customer who eventually churns.
- Contacting a customer who would not have churned.
- Spending operational resources on customer outreach.

These considerations help connect predictive model performance with business decision-making.

---

## 12. Model Evaluation and Comparison

Different evaluation metrics are used depending on the analytical problem.

### Classification Metrics

| Metric | Purpose |
|---|---|
| Accuracy | Overall prediction correctness |
| Precision | Reliability of positive churn predictions |
| Recall | Ability to identify actual churn customers |
| F1 Score | Balance between precision and recall |
| ROC-AUC | Ability to distinguish between the two classes |
| PR-AUC | Precision-recall performance, especially useful for imbalanced data |

### Regression Metrics

| Metric | Purpose |
|---|---|
| MAE | Average absolute prediction error |
| RMSE | Error measure that penalizes larger mistakes |
| R² | Explained variation in the target variable |

### Clustering Evaluation

Customer clusters are examined based on their characteristics and separation to understand whether the resulting groups provide meaningful business insights.

The project uses different evaluation approaches for each task because classification, regression, and clustering solve different analytical problems.

---

## 13. Business Recommendations

Based on the analytical objectives and model outputs, the following recommendations can support NovaLink Mobile.

### 1. Prioritize High-Risk Customers

Use churn probabilities to rank customers by predicted risk.

Allocate retention resources to the highest-risk customers while respecting the 8% review-capacity constraint.

### 2. Personalize Retention Strategies

Retention actions should consider customer satisfaction, dropped-call rates, support interactions, billing patterns, and other relevant customer characteristics.

A single retention strategy may not work equally well for every customer.

### 3. Improve Telecom Plan Fit

Use predicted next-month data consumption to identify customers whose current data allowances may not match their expected usage.

Customers approaching or exceeding their allowances may benefit from suitable higher-capacity plans, while customers with consistently low usage may benefit from reviewing lower-cost alternatives.

### 4. Monitor Usage Trends

Regularly monitor customer data consumption to identify changes in usage patterns.

This can help the company respond proactively to increasing or decreasing consumption.

### 5. Use Customer Segmentation for Targeted Campaigns

Use customer clusters to understand different behavioral groups and design more relevant communication and retention campaigns.

### 6. Monitor Model Performance

Evaluate predictive models periodically using new customer data.

Changes in customer behavior, service quality, and market conditions can affect model performance over time.

### 7. Combine Predictions with Business Judgment

Model outputs should support business decisions rather than automatically determine customer treatment.

Retention teams should consider customer context, operational costs, and the effectiveness of previous retention actions.

---

## 14. Technologies and Tools Used

| Technology / Tool | Purpose |
|---|---|
| Python | Data processing and model development |
| Jupyter Notebook | Project implementation and analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning, preprocessing, regression, classification, and clustering |
| TensorFlow / Keras | Neural network development |
| SQL | Structured data retrieval and analysis |
| MySQL / Workbench | SQL practice and database querying |

---

## 15. Project Repository Structure

The GitHub repository contains the main project notebook and documentation.

```text
UC05_Telecom_Plan_Fit_Analysis/
│
├── Ipynb_Notebook/
│   └── UC05_Telecom_Plan_Fit_Analysis.ipynb
│
├── .gitattributes
├── .gitignore
└── README.md
```

### Local Project Assets

The following files are retained in the local project folder and excluded from GitHub because of their size:

```text
UC05_Telecom_Plan_Fit_Analysis/
│
├── dataset/
│   └── raw/
│       └── UC05_Telecom_Plan_Fit_Unclean_600k.jsonl
│
└── Ipynb_Notebook/
    └── Models/
        ├── wider_mlp.keras
        └── random_forest_regression.pkl
```

### Saved Model Artifacts

| File | Description |
|---|---|
| `wider_mlp.keras` | Trained Wider MLP churn classification model |
| `random_forest_regression.pkl` | Trained Random Forest data usage regression model |

**Important:** The raw dataset and trained model artifacts are available in the local project folder but are not included in the GitHub repository. The notebook and README are included in GitHub.

---

## 16. How to Run the Project

### Prerequisites

Install Python and Jupyter Notebook, along with the required project libraries.

Example installation:

```bash
pip install pandas numpy matplotlib seaborn
pip install scikit-learn tensorflow joblib
pip install jupyter
```

### Execution Steps

1. Clone or download the GitHub repository.
2. Open the project folder.
3. Place the original dataset in the expected local dataset directory.
4. Ensure the saved model files are available in the expected Models directory if using saved-model inference.
5. Open `UC05_Telecom_Plan_Fit_Analysis.ipynb` using Jupyter Notebook.
6. Configure the notebook's file paths if your local folder structure differs.
7. Execute the notebook cells in sequence.

**Note:** The dataset and saved model files are not downloaded automatically from GitHub. They must be made available locally before running notebook sections that depend on them.

---

## 17. Key Project Outcomes

The project brings together three complementary analytical approaches:

| Analytical Task | Selected Approach | Business Purpose |
|---|---|---|
| Churn Classification | Wider MLP | Identify customers at risk of leaving |
| Data Usage Regression | Random Forest Regression | Forecast next-month data consumption |
| Customer Segmentation | K-Means Clustering | Identify groups with similar customer characteristics |

### Final Selected Model Results

| Task | Model | Test Results |
|---|---|---|
| Churn Classification | Wider MLP | Accuracy: 70.15%, Recall: 64.74%, PR-AUC: 41.09% |
| Data Usage Regression | Random Forest Regression | MAE: 4.2888 GB, RMSE: 7.9840 GB, R²: 0.9532 |

The project also incorporates an 8% customer review-capacity constraint to connect churn predictions with operational retention planning.

---

## 18. Conclusion

The **UC05 Telecom Customer Plan Fit and Retention Analysis** project demonstrates how data analytics, SQL, machine learning, and deep learning can be combined to address practical telecommunications business challenges.

Through data cleaning, exploratory analysis, chronological model evaluation, churn classification, data usage forecasting, and customer segmentation, the project develops a structured approach to understanding customer behavior.

The churn classification model helps identify customers who may require retention attention, while the regression model provides estimates of future data consumption. Customer segmentation adds another perspective by grouping customers with similar characteristics.

Most importantly, the project connects analytical outputs to business constraints by considering the company's limited 8% customer review capacity.

Overall, the solution demonstrates how predictive analytics can support more informed customer retention decisions, improved telecom plan fit, and proactive customer management.

---

## Team HUB-B2

**Project:** UC05 – Telecom Customer Plan Fit and Retention Analysis  
**Business Scenario:** NovaLink Mobile  
**Team Members:** Madhu Kunchala, Suman Srinivas, Manda Lohitha, Veerapaneni Sreya Angelin, Mohammad Arfan