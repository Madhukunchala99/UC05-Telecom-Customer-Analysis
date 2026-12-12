# Telecom Customer Analytics
## Customer Churn Prediction and Next-Month Data Usage Forecasting

---

## 1. Project Overview

The Telecom Customer Analytics project focuses on analyzing telecom customer behavior using data analytics, statistical techniques, Machine Learning, and Deep Learning.

Telecommunication companies generate large amounts of customer data related to service usage, billing, network performance, customer satisfaction, and subscription patterns. Analyzing this information can help businesses understand customer behavior, identify potential churn risks, and predict future data consumption.

This project develops an end-to-end analytics workflow addressing two important business problems:

1. **Customer Churn Prediction:** Predict whether a customer is likely to leave the telecom service within the next 30 days.
2. **Next-Month Data Usage Forecasting:** Predict the amount of data a customer is expected to consume in the following month.

The project also includes customer segmentation, statistical analysis, SQL-based exploration, and business recommendations to support customer retention and data plan optimization.

## 2. Project Objectives

The primary objectives are:

- Understand telecom customer behavior and usage patterns.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA) to identify meaningful patterns.
- Apply statistical techniques to investigate relationships between customer attributes and churn.
- Use SQL for structured data analysis.
- Perform feature engineering to improve model inputs.
- Apply chronological data splitting to maintain temporal consistency.
- Develop multiple Machine Learning and Deep Learning models.
- Evaluate and compare classification and regression models.
- Identify customers with higher predicted churn risk.
- Forecast next-month customer data usage.
- Analyze customer segments based on churn risk and usage categories.
- Generate actionable business recommendations.

## 3. Business Problems

### 3.1 Customer Churn Prediction

Customer churn occurs when a customer discontinues or leaves a telecom service.

Losing customers can negatively affect revenue, customer acquisition costs, and long-term business growth.

The classification component aims to identify customers who may churn within the next 30 days.

The business objective is to prioritize customers for retention review while considering a limited review capacity of 8%.

### 3.2 Next-Month Data Usage Forecasting

Customers have different data consumption patterns depending on their service plans, usage behavior, and other factors.

Accurately forecasting future data usage can help telecom providers:

- Understand upcoming data requirements.
- Identify potential data allowance mismatches.
- Improve data plan recommendations.
- Support network and resource planning.
- Reduce customer dissatisfaction caused by insufficient data allowances.

This problem is addressed as a regression task.

## 4. Dataset Description

The project uses a telecom customer dataset containing information about customer profiles, subscription details, usage patterns, billing behavior, network performance, and churn-related information.

The dataset includes information such as:

- Customer identification.
- Snapshot month.
- Region and plan type.
- Contract type.
- Customer service and usage characteristics.
- Data consumption and remaining allowance.
- Network performance indicators.
- Customer churn information.
- Future data usage information.

The dataset is used for both classification and regression tasks.

### Target Variables

| Task | Target Variable | Problem Type |
|---|---|---|
| Churn Prediction | `churn_next_30d` | Binary Classification |
| Data Usage Forecasting | Next-month data usage | Regression |

The churn target represents whether a customer is expected to churn within the next 30 days.

The regression target represents the customer's data consumption in the following month.

## 5. Technologies and Tools Used

### Programming Language
- Python

### Development Environment
- Jupyter Notebook

### Data Manipulation
- Pandas
- NumPy

### Data Visualization
- Matplotlib
- Seaborn

### Statistical Analysis
- SciPy
- Statistical hypothesis testing
- Correlation analysis

### Machine Learning
- Scikit-learn
- Logistic Regression
- Random Forest
- Other evaluated classification and regression algorithms

### Deep Learning
- TensorFlow
- Keras
- Artificial Neural Networks
- Multi-Layer Perceptrons (MLP)

### Database Analysis
- SQL

## 6. Project Methodology

The project follows a structured analytical workflow.

### 6.1 Data Loading and Understanding

- Loaded the telecom customer dataset.
- Examined the dataset structure and dimensions.
- Reviewed column names and data types.
- Identified target variables.
- Examined basic statistical summaries.

### 6.2 Data Cleaning and Preprocessing

Data quality checks were performed to prepare the dataset for analysis.

Activities included:

- Identifying missing values.
- Analyzing missing value percentages.
- Checking duplicate records.
- Examining invalid or inconsistent values.
- Handling missing data where appropriate.
- Reviewing numerical and categorical variables.

### 6.3 Exploratory Data Analysis (EDA)

EDA was performed to understand customer behavior and identify important patterns.

The analysis included:

- Customer distribution analysis.
- Churn distribution analysis.
- Contract type analysis.
- Plan type analysis.
- Regional comparisons.
- Data usage analysis.
- Remaining data allowance analysis.
- Network performance analysis.
- Customer behavior comparisons.
- Visualization of relationships between important variables.

### 6.4 Statistical Analysis

Statistical methods were used to investigate relationships between customer attributes and churn behavior.

The analysis included:

- Correlation analysis.
- Chi-square tests for categorical relationships.
- Comparison of churn rates across customer groups.
- Statistical investigation of important customer characteristics.

### 6.5 SQL Analysis

SQL was used for structured data exploration and business-oriented analysis.

The analysis focused on:

- Customer group comparisons.
- Churn-related summaries.
- Usage pattern analysis.
- Aggregations and filtering.
- Business-focused customer insights.

### 6.6 Feature Engineering

Feature engineering was performed to create meaningful model inputs.

The preprocessing workflow included:

- Preparing numerical and categorical features.
- Encoding categorical variables.
- Handling missing feature values.
- Preparing model-ready datasets.
- Separating predictors from target variables.
- Applying appropriate preprocessing for different model types.

### 6.7 Chronological Data Splitting

Training, validation, and testing datasets were prepared using chronological splitting.

This approach preserves the time-based nature of telecom customer records and helps evaluate model performance on later observations.

Separate datasets were prepared for churn classification and data usage regression.

## 7. Churn Prediction – Classification

### 7.1 Objective

The objective is to predict whether a customer will churn within the next 30 days.

This is a binary classification problem.

### 7.2 Model Development

Multiple Machine Learning and Deep Learning models were developed and evaluated.

The modelling process included:

- Model training.
- Validation performance evaluation.
- Hyperparameter experimentation.
- Model comparison.
- Classification threshold and review-capacity considerations.

### 7.3 Evaluation Metrics

The classification models were evaluated using:

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall prediction correctness. |
| Precision | Measures how many predicted churn customers actually churn. |
| Recall | Measures how many actual churn customers are identified. |
| F1-Score | Balances precision and recall. |
| ROC-AUC | Measures the model's ability to distinguish between classes. |
| PR-AUC | Evaluates precision-recall performance, particularly for imbalanced datasets. |

### 7.4 Selected Churn Model

**Selected Model: Wider MLP**

The Wider Multi-Layer Perceptron was selected based on its performance under the project's 8% customer-review capacity objective.

Final test results:

| Evaluation Metric | Test Result |
|---|---:|
| Accuracy | 70.15% |
| Recall | 64.74% |
| PR-AUC | 41.09% |

The selected model provides churn-risk predictions that can help prioritize customers for retention review.

## 8. Next-Month Data Usage Forecasting – Regression

### 8.1 Objective

The objective is to estimate the amount of data a customer is expected to consume in the following month.

This is a regression problem because the target variable represents a continuous numerical value.

### 8.2 Model Development

Multiple Machine Learning and Deep Learning approaches were developed and compared.

The modelling process included:

- Training regression models.
- Evaluating predictions on validation data.
- Comparing model performance.
- Testing the selected model on unseen test data.

### 8.3 Evaluation Metrics

| Metric | Purpose |
|---|---|
| MAE | Measures the average absolute prediction error. |
| RMSE | Penalizes larger prediction errors more heavily. |
| R² Score | Measures how much variation in the target is explained by the model. |

### 8.4 Selected Regression Model

**Selected Model: Random Forest Regression**

Final test results:

| Evaluation Metric | Test Result |
|---|---:|
| MAE | 4.2888 GB |
| RMSE | 7.9840 GB |
| R² Score | 0.9532 |

The model achieved a strong R² score, indicating that it explains a substantial proportion of the variation in next-month data usage.

The MAE indicates an average absolute prediction error of approximately 4.29 GB.

## 9. Customer Segmentation and Business Analysis

Additional analysis was conducted to understand customer behavior using churn-risk predictions and data usage predictions.

### 9.1 Churn Risk Segmentation

Customers were grouped into different predicted churn-risk categories.

The segmentation helps distinguish customers who may require different levels of retention attention.

Actual churn rates were also examined across predicted risk categories to understand whether the segments reflected meaningful differences in customer behavior.

### 9.2 Predicted Usage Segmentation

Customers were grouped according to predicted data usage categories:

- Low Usage
- Moderate Usage
- Near Limit
- Over Allowance

This categorization helps understand potential differences between customer consumption patterns and available data allowances.

### 9.3 Combined Customer Analysis

Churn-risk segments and predicted usage categories were analyzed together.

This provides a more comprehensive view of customer behavior and helps identify customer groups that may require further investigation.

### 9.4 Data Allowance Mismatch Analysis

The analysis also examined potential mismatches between customer data consumption and available allowances.

These insights can support data plan suitability reviews and customer service improvements.

## 10. Key Business Recommendations

Based on the project analysis and model results, the following recommendations are proposed.

### 10.1 Prioritize High-Risk Customers

- Use churn probabilities to prioritize customers for retention review.
- Focus initial attention on customers with higher predicted churn risk.
- Apply the 8% review capacity as a prioritization constraint.

### 10.2 Personalize Retention Strategies

- Examine customer satisfaction and service-related indicators.
- Review dropped-call rates and network performance.
- Analyze support interactions and billing patterns.
- Develop appropriate retention strategies based on customer needs.

### 10.3 Improve Data Plan Recommendations

- Identify customers whose predicted usage is close to or above their data allowance.
- Review potential data allowance mismatches.
- Consider suitable data plans based on expected consumption.

### 10.4 Improve Customer Experience

- Monitor network-related customer issues.
- Identify customers experiencing repeated service problems.
- Use analytical insights to support better service decisions.

### 10.5 Support Business Planning

- Use usage forecasts to understand future data requirements.
- Use churn-risk predictions to support retention planning.
- Combine customer segmentation insights with business decision-making.

## 11. Final Project Results

The final selected models and their test performance are summarized below.

| Task | Selected Model | Evaluation Metric | Test Result |
|---|---|---|---:|
| Churn Classification | Wider MLP | Accuracy | 70.15% |
| Churn Classification | Wider MLP | Recall | 64.74% |
| Churn Classification | Wider MLP | PR-AUC | 41.09% |
| Usage Regression | Random Forest Regression | MAE | 4.2888 GB |
| Usage Regression | Random Forest Regression | RMSE | 7.9840 GB |
| Usage Regression | Random Forest Regression | R² | 0.9532 |

These results represent the selected models' reported test performance.

## 12. Project Structure

The submission contains the dataset and the completed Jupyter Notebook.

```text
UC05_Telecom_Customer_Analysis/
│
├── UC05_Telecom_Customer_Analysis.ipynb
│
├── telecom_customers.jsonl
│
└── README.md
```

The filenames above should be adjusted to match the actual submitted files.

## 13. Installation and Execution

### Prerequisites

- Python 3.x
- Jupyter Notebook or JupyterLab
- Required Python libraries

### Install Required Libraries

Install the commonly used libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy tensorflow jupyter
```

A SQL engine or database environment may also be required depending on the SQL implementation used in the notebook.

### Run the Project

1. Download or extract the project ZIP file.
2. Keep the dataset and notebook in their expected locations.
3. Open a terminal in the project directory.
4. Start Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `UC05_Telecom_Customer_Analysis.ipynb`.
6. Execute the notebook cells sequentially.

**Note:** If the notebook uses specific dataset paths or additional libraries, update the paths and install the required dependencies accordingly.

## 14. Expected Outcomes

The project demonstrates how telecom customer data can be used to:

- Understand customer churn patterns.
- Predict potential customer churn.
- Forecast next-month data usage.
- Identify customers requiring retention attention.
- Analyze customer usage and allowance mismatches.
- Generate actionable business insights.
- Support data-driven customer retention and service planning.

## 15. Conclusion

The Telecom Customer Analytics project successfully developed an analytical workflow for customer churn prediction and next-month data usage forecasting.

The Wider MLP was selected for churn classification based on the 8% customer-review capacity objective, while Random Forest Regression was selected for next-month data usage prediction.

The project also demonstrated the value of combining customer segmentation, statistical analysis, SQL, Machine Learning, and Deep Learning to understand telecom customer behavior.

Overall, the developed analytical workflow provides decision-support insights that can help telecom businesses prioritize customer retention efforts, forecast data consumption, evaluate data plan suitability, and make more informed service decisions.

---

**Project Domain:** Telecommunications / Customer Analytics

**Project Type:** Machine Learning, Deep Learning, Classification, Regression, and Business Analytics

**Primary Applications:** Customer Churn Prediction and Data Usage Forecasting
