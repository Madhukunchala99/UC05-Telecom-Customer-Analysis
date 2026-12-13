# UC05 – Telecom Customer Plan Fit and Retention Analysis

## NovaLink Mobile | Customer Churn Prediction, Data Usage Forecasting & Customer Segmentation

---

## 1. Team Information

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

## 2. Project Overview

The **Telecom Customer Plan Fit and Retention Analysis** project focuses on understanding telecom customer behavior, predicting customer churn, forecasting future data consumption, and identifying meaningful customer segments.

The project is based on a business scenario involving **NovaLink Mobile**, a telecommunications service provider.

The company wants to:
- Identify customers who are likely to leave within the next 30 days.
- Understand customer behavior and usage patterns.
- Forecast customers' next-month data consumption.
- Identify customers who may be using unsuitable telecom plans.
- Group customers with similar characteristics.
- Prioritize customer retention activities when the retention team can review only 8% of the customer base.

We developed an analytical solution combining data cleaning, SQL-based analysis, exploratory data analysis, feature engineering, machine learning, deep learning, regression, and unsupervised learning.

### Three Main Analytical Tasks

1. **Customer Churn Classification:** Predict whether a customer is likely to churn within the next 30 days.
2. **Next-Month Data Usage Regression:** Predict how much data a customer is expected to consume in the following month.
3. **Customer Segmentation:** Group customers according to their usage, spending, support requirements, and network experience using K-Means clustering.

---

## 3. Business Problem and Questions

Telecommunication companies face challenges in retaining customers and ensuring that customers are using suitable plans.

Some customers may discontinue their services because of dissatisfaction, poor service experience, billing concerns, or unsuitable plans. At the same time, some customers may consume more data than their current allowances provide, while others may consistently underuse their plans.

Contacting every customer is expensive and operationally difficult.

NovaLink Mobile therefore needs a data-driven approach to identify customers requiring attention and support better business decisions.

### Business Questions

The project addresses the following questions:

1. Which customers are more likely to churn in the next 30 days?
2. What customer characteristics and usage patterns are associated with churn?
3. How accurately can next-month data usage be predicted?
4. Which customers may exceed their available data allowances?
5. Which customers may be underusing their current plans?
6. Can customers be grouped into meaningful behavioral segments?
7. How can the company prioritize retention activities when only 8% of customers can be reviewed?
8. How can analytical results support better customer retention and telecom plan recommendations?

---

## 4. Project Objectives

The major objectives of the project are:

1. Load and inspect the provided telecom customer dataset.
2. Clean and validate customer records.
3. Identify and remove duplicate records.
4. Perform exploratory data analysis to understand customer behavior.
5. Use SQL for structured data retrieval and business-oriented analysis.
6. Analyze relationships between customer attributes.
7. Prepare features for classification, regression, and clustering.
8. Develop and compare machine learning and deep learning models for churn prediction.
9. Develop regression models for next-month data usage forecasting.
10. Apply K-Means clustering to identify customer segments.
11. Evaluate models using appropriate performance metrics.
12. Apply the 8% customer review-capacity constraint.
13. Convert analytical findings into practical business recommendations.

---

## 5. Dataset Description

### Dataset Details

| Attribute | Description |
|---|---|
| Business Scenario | NovaLink Mobile |
| Dataset File | `UC05_Telecom_Plan_Fit_Unclean_600k.jsonl` |
| Original Records | 600,000 |
| Number of Fields | 20 |
| Format | JSON Lines (JSONL) |
| Coverage Period | January–December 2025 |
| Main Tasks | Classification, Regression, Clustering |

The dataset contains telecom customer information, usage characteristics, subscription details, and business-related attributes.

### Prediction Targets

**1. Churn Classification**

`churn_next_30d`

This target indicates whether a customer is expected to churn within the next 30 days.

**2. Data Usage Regression**

`next_month_data_gb`

This target represents the customer's expected data consumption in the following month, measured in gigabytes.

### Data Cleaning Results

The original dataset contained 600,000 records.

During data validation:

- Duplicate records were identified.
- Missing values were inspected.
- Data types and numerical ranges were checked.
- Invalid values were handled.
- Target labels were validated.
- Customer identifiers and prediction targets were excluded from model input features where appropriate.

**Duplicate removal result:**

| Description | Records |
|---|---:|
| Original records | 600,000 |
| Exact duplicate records removed | 7,200 |
| Remaining records | 592,800 |

The cleaned dataset contains 592,800 records before additional task-specific exclusions or filtering.

The original raw dataset was preserved separately from the cleaned data.

---

## 6. Project Workflow and Methodology

The project followed a structured data science workflow.

### 6.1 Data Ingestion

- Loaded the original JSONL dataset.
- Inspected the dataset structure.
- Examined available fields and data types.
- Checked the number of records.
- Prepared the data for analysis.

### 6.2 Data Cleaning and Validation

- Identified and removed exact duplicates.
- Checked missing values.
- Validated numerical and categorical columns.
- Inspected invalid values and ranges.
- Validated prediction targets.
- Separated identifiers and target variables from model input features.

### 6.3 SQL-Based Analysis

SQL was used to practice structured data analysis and investigate customer information.

The SQL analysis covered:

- Selecting required customer attributes.
- Filtering customer records.
- Grouping customers by relevant categories.
- Aggregating customer statistics.
- Summarizing usage and customer characteristics.
- Investigating business patterns through queries.

### 6.4 Exploratory Data Analysis (EDA)

EDA was performed to understand customer behavior and identify patterns in the dataset.

The analysis included:

- Dataset dimensions and data types.
- Missing-value analysis.
- Duplicate-record analysis.
- Descriptive statistics.
- Numerical feature distributions.
- Categorical feature distributions.
- Customer churn patterns.
- Data usage patterns.
- Relationships between customer attributes.
- Correlation analysis.
- Business-oriented visualizations.

EDA helped us understand the dataset before developing predictive models.

### 6.5 Feature Engineering and Preprocessing

The preprocessing workflow included:

- Selecting relevant input features.
- Excluding customer identifiers.
- Excluding target variables from model inputs.
- Encoding categorical variables.
- Preparing numerical features.
- Handling missing values.
- Creating separate feature sets for classification, regression, and clustering.

---

## 7. Time-Based Model Development Strategy

The project used chronological data splitting to represent a realistic forecasting scenario.

| Dataset Split | Period | Purpose |
|---|---|---|
| Training | January–August 2025 | Model learning |
| Validation | September–October 2025 | Model selection and tuning |
| Testing | November–December 2025 | Final performance evaluation |

### Why Chronological Splitting?

Customer behavior can change over time.

Using earlier months for training and later months for validation and testing helps evaluate how models perform on future periods.

It also reduces the risk of using future information to predict past outcomes.

The validation dataset was used for model comparison and selection, while the test dataset was reserved for final evaluation.

---

## 8. Customer Churn Classification

### Objective

The objective was to predict whether a customer is likely to leave the telecom service within the next 30 days.

Target variable:

`churn_next_30d`

This is a binary classification problem.

### Model Development

Multiple classification approaches were explored as part of model development.

The workflow included:

1. Preparing the churn classification target.
2. Selecting relevant customer features.
3. Preprocessing numerical and categorical variables.
4. Training candidate classification models.
5. Evaluating models using validation data.
6. Comparing classification performance.
7. Selecting the model based on predictive performance and business requirements.
8. Evaluating the selected model on the test dataset.

### Selected Model: Wider Multi-Layer Perceptron (MLP)

The selected churn classification model is the **Wider MLP**.

Notebook model variable:

`mlp_churn_wide`

### Final Test Results

| Evaluation Metric | Test Result |
|---|---:|
| Accuracy | 70.15% |
| Precision | 31.76% |
| Recall | 64.74% |
| F1 Score | 42.62% |
| ROC-AUC | 74.26% |
| PR-AUC | 41.09% |

### Metric Interpretation

- **Accuracy:** Measures the overall proportion of correct predictions.
- **Precision:** Measures how many customers predicted as churners actually churned.
- **Recall:** Measures how many actual churn customers were identified.
- **F1 Score:** Balances precision and recall.
- **ROC-AUC:** Measures the model's ability to distinguish between churn and non-churn customers.
- **PR-AUC:** Evaluates precision-recall performance, particularly useful for imbalanced datasets.

### Why Was Wider MLP Selected?

The Wider MLP was selected as the churn model for the final business analysis.

The project also considers the company's limited retention review capacity. Therefore, model predictions need to be converted into a practical customer prioritization strategy rather than relying only on accuracy.

---

## 9. Next-Month Data Usage Regression

### Objective

The regression task predicts how much data a customer is expected to consume during the following month.

Target variable:

`next_month_data_gb`

This is a supervised regression problem.

### Models Evaluated

The project evaluated the following regression approaches:

1. Linear Regression
2. Random Forest Regression
3. MLP Regression

### Model Comparison

| Model | Test MAE (GB) | Test RMSE (GB) | Test R² |
|---|---:|---:|---:|
| Linear Regression | 4.4164 | 8.8368 | 0.9427 |
| Random Forest Regression | 4.2888 | 7.9840 | 0.9532 |
| MLP Regression | 4.4451 | Not reported here | 0.9487 |

### Selected Model: Random Forest Regression

The Random Forest Regression model was selected because it achieved:

- The lowest reported MAE of 4.2888 GB.
- The lowest reported RMSE of 7.9840 GB.
- The highest R² score of 0.9532.

Notebook model variable:

`rf_reg_model`

### Metric Interpretation

- **MAE:** Measures the average absolute difference between actual and predicted data usage.
- **RMSE:** Measures prediction error while giving greater weight to larger errors.
- **R² Score:** Measures how much of the variation in the target variable is explained by the model.

The R² score of 0.9532 indicates that the selected model explains approximately 95.32% of the variation in the test target under the evaluated setup.

### Business Relevance

Next-month usage predictions can help NovaLink Mobile:

- Identify customers approaching their data limits.
- Identify customers who may exceed their current allowances.
- Identify customers who consistently use less data than their plans provide.
- Support data-driven telecom plan recommendations.
- Understand future customer consumption patterns.

---

## 10. Customer Segmentation Using K-Means

### Objective

The project also implemented K-Means clustering to group customers based on their telecom usage and service characteristics.

Unlike classification and regression, clustering is an unsupervised learning technique. It does not require a predefined target label.

The purpose was to discover customer groups that share similar characteristics.

### Features Used

The five numerical features used for clustering were:

1. `data_usage_gb`
2. `voice_minutes`
3. `monthly_fee_inr`
4. `support_contacts_30d`
5. `avg_download_mbps`

### K-Means Implementation Methodology

The following steps were performed:

1. Selected the five required features from the cleaned dataset.
2. Converted the selected features into numeric values.
3. Replaced infinite values with missing values.
4. Removed rows where all five selected features were missing.
5. Handled remaining missing values using median imputation.
6. Selected a sample of 30,000 customers.
7. Standardized features using `StandardScaler`.
8. Applied K-Means with four clusters.
9. Assigned cluster labels to customers.
10. Calculated cluster sizes and percentages.
11. Calculated average feature values for each cluster.
12. Interpreted the resulting customer segments.

### Clustering Configuration

| Parameter | Value |
|---|---|
| Algorithm | K-Means |
| Number of Clusters | 4 |
| Sample Size | 30,000 |
| Feature Scaling | StandardScaler |
| Random State | 42 |
| Initialization Runs (`n_init`) | 10 |
| Missing-Value Handling | Median Imputation |

### K-Means Cluster Distribution

The K-Means implementation successfully assigned all 30,000 sampled customers to four clusters.

| Cluster | Customer Count | Percentage |
|---|---:|---:|
| Cluster 0 | 12,947 | 43.16% |
| Cluster 1 | 6,022 | 20.07% |
| Cluster 2 | 8,067 | 26.89% |
| Cluster 3 | 2,964 | 9.88% |
| **Total** | **30,000** | **100.00%** |

### Cluster Profiles

The following table shows the average feature values for each cluster.

| Cluster | Customers | Data Usage (GB) | Voice Minutes | Monthly Fee (₹) | Support Contacts | Download Speed (Mbps) |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 12,947 | 9.50 | 260.55 | 363.09 | 0.50 | 48.48 |
| 1 | 6,022 | 11.68 | 279.55 | 401.92 | 2.56 | 54.88 |
| 2 | 8,067 | 36.76 | 549.07 | 875.33 | 0.91 | 143.63 |
| 3 | 2,964 | 107.87 | 663.65 | 1,174.98 | 1.19 | 282.41 |

### Interpretation of Customer Segments

**Cluster 0 – Low Usage, Low Support**

- Contains 12,947 customers (43.16%).
- Average data usage: 9.50 GB.
- Average monthly fee: ₹363.09.
- Average support contacts: 0.50.

This is the largest customer group. It represents customers with relatively low data consumption, lower subscription spending, and fewer support interactions.

**Cluster 1 – Low Usage, High Support**

- Contains 6,022 customers (20.07%).
- Average data usage: 11.68 GB.
- Average monthly fee: ₹401.92.
- Average support contacts: 2.56.

This segment has relatively low data consumption but the highest average support contact frequency.

It may indicate an opportunity to investigate customer experience issues and understand why these customers contact support more frequently.

**Cluster 2 – Moderate-to-High Usage**

- Contains 8,067 customers (26.89%).
- Average data usage: 36.76 GB.
- Average monthly fee: ₹875.33.
- Average download speed: 143.63 Mbps.

This segment represents customers with higher usage and subscription spending compared with Clusters 0 and 1.

**Cluster 3 – Very High Usage**

- Contains 2,964 customers (9.88%).
- Average data usage: 107.87 GB.
- Average voice minutes: 663.65.
- Average monthly fee: ₹1,174.98.
- Average download speed: 282.41 Mbps.

This segment has the highest average data usage, voice activity, subscription spending, and download speed.

### Business Relevance of K-Means

The four clusters can support different customer strategies:

- **Cluster 0:** Explore affordable plan recommendations and suitable upgrades based on customer requirements.
- **Cluster 1:** Investigate frequent support interactions and opportunities to improve customer experience.
- **Cluster 2:** Review plans that accommodate higher data usage and network requirements.
- **Cluster 3:** Focus on retaining high-value customers and maintaining service quality.

**Important:** Cluster numbers are algorithm-generated labels. Their business interpretations are based on the actual average feature values, not predefined customer categories.

---

## 11. Customer Review Capacity and Churn Prioritization

### Business Constraint

NovaLink Mobile has limited resources for contacting customers.

The retention team can review only **8% of the customer base**.

This means the company cannot contact every customer predicted to churn.

### Risk-Based Prioritization

The churn model's predicted probabilities can be used to rank customers from highest to lowest predicted churn risk.

The prioritization process is:

1. Generate churn probabilities for customers.
2. Rank customers by predicted churn probability.
3. Calculate the maximum number of customers that can be reviewed using the 8% constraint.
4. Select the highest-risk customers within that capacity.
5. Prioritize those customers for retention review.

### Actual Test Review Results

| Metric | Result |
|---|---:|
| Test customers selected for review | 8,411 |
| Actual churners identified in selected group | 4,354 |
| Percentage of all actual test churners captured | 24.19% |
| Precision within selected review group | 51.77% |

### Business Interpretation

The selected review group contained 8,411 customers, of whom 4,354 were actual churners.

This means approximately 51.77% of the customers selected for review were actual churners.

The selected group captured approximately 24.19% of all actual churners in the test dataset.

The 51.77% review-group precision is different from the model's overall test precision of 31.76%.

### Why This Matters

The 8% constraint represents the retention team's operational capacity, not the churn rate and not the model's classification threshold.

By prioritizing customers with the highest predicted churn probabilities, the company can use its limited retention resources more efficiently.

---

## 12. Detailed Business Insights and Findings

The combined analysis produced several important findings for NovaLink Mobile.

### 12.1 Churn Risk Across Customer Segments

Customers were grouped into three churn-risk categories.

| Churn Risk Segment | Customer Count | Actual Churn Rate |
|---|---:|---:|
| Low Risk | 28,613 | 5.58% |
| Medium Risk | 51,530 | 14.13% |
| High Risk | 22,964 | 38.17% |

**Finding:**

The high-risk segment has a substantially higher actual churn rate than the medium- and low-risk segments.

**Business Insight:**

The company should prioritize high-risk customers for retention review while considering the 8% operational capacity.

### 12.2 High-Risk Customer Characteristics

The high-risk customer analysis revealed:

- Standard plans contributed the largest number of high-risk customers.
- Month-to-month contracts contributed the largest high-risk customer group.

**Business Insight:**

NovaLink Mobile should investigate service experience, contract preferences, billing patterns, and other customer characteristics within these groups before designing targeted retention campaigns.

These observations identify groups for further investigation; they do not by themselves establish that the plan type or contract type causes churn.

### 12.3 Customers Selected Under the 8% Review Capacity

The test review exercise selected 8,411 customers and identified 4,354 actual churners within that group.

**Finding:**

Approximately 51.77% of the selected review group were actual churners, and the selected group captured 24.19% of all actual test churners.

**Business Insight:**

Probability-based ranking provides a practical way to prioritize limited retention resources.

### 12.4 High-Risk Customers with Potential Data Allowance Mismatch

The analysis identified **4,132 high-risk customers** predicted to exceed their current data allowance.

**Business Insight:**

These customers may require both retention attention and telecom plan-fit evaluation.

The company can investigate suitable higher-data plans, service quality, and personalized offers for these customers.

### 12.5 Data Usage Across Churn-Risk Segments

The analysis showed that data usage distributions were relatively similar across the low-, medium-, and high-risk churn segments.

**Business Insight:**

High churn risk does not necessarily mean high data consumption.

Churn prediction and data usage forecasting should therefore be treated as separate analytical problems. A customer may have a high churn risk without being a high data user.

### 12.6 K-Means Customer Segmentation Findings

The K-Means analysis identified four distinct customer groups:

- Cluster 0 was the largest group, containing 43.16% of sampled customers, with low usage and fewer support interactions.
- Cluster 1 contained 20.07% of sampled customers and had the highest average support contact frequency.
- Cluster 2 contained 26.89% of sampled customers and represented moderate-to-high usage.
- Cluster 3 contained 9.88% of sampled customers and had the highest average data usage and monthly fee.

**Business Insight:**

Different customer groups may need different plan recommendations, service improvements, and customer engagement strategies.

### 12.7 Overall Business Findings

The project highlights the following key findings:

1. High-risk customers have a higher actual churn rate and should receive priority attention.
2. Standard plans and month-to-month contracts contributed the largest high-risk customer groups in the analysis.
3. The 8% review-capacity strategy converts churn probabilities into a practical retention review queue.
4. Some high-risk customers may also have data allowance mismatches.
5. Churn risk and data usage are separate dimensions and should be evaluated independently.
6. K-Means clustering reveals customer groups with different usage, spending, support, and network characteristics.
7. Combining classification, regression, and clustering provides a broader understanding of customer behavior.

---

## 13. Business Recommendations

Based on the analytical results, the following recommendations are proposed for NovaLink Mobile.

### 1. Prioritize High-Risk Customers

- Use churn probabilities to rank customers by predicted risk.
- Focus retention efforts on the highest-risk customers.
- Respect the 8% customer review-capacity constraint.

### 2. Personalize Retention Strategies

- Investigate customer satisfaction.
- Review dropped-call rates.
- Examine support interactions.
- Understand billing patterns and contract preferences.
- Design suitable retention campaigns for different customer groups.

### 3. Improve Telecom Plan Fit

- Use predicted next-month data consumption to identify potential plan mismatches.
- Review customers approaching or exceeding their data allowances.
- Explore suitable higher-data plans for customers with increasing consumption.
- Consider lower-cost alternatives for customers who consistently underuse their allowances.

### 4. Monitor Usage Trends

- Regularly monitor customer data consumption.
- Identify changes in usage patterns.
- Use forecasts to support proactive plan recommendations.

### 5. Use Customer Segmentation for Targeted Campaigns

- Investigate the higher support requirements observed in Cluster 1.
- Explore suitable plan options for lower-usage customers in Clusters 0 and 1.
- Review plan fit for customers in Cluster 2.
- Focus on service quality and retention for higher-usage customers in Cluster 3.

### 6. Investigate High-Risk Plan and Contract Groups

- Further investigate Standard-plan customers in the high-risk group.
- Review month-to-month contract customers.
- Examine whether customer experience, service quality, billing, or other factors are associated with their churn risk.

### 7. Monitor Model Performance

- Evaluate predictive models periodically using new customer data.
- Monitor changes in customer behavior.
- Reassess model performance as business conditions change.

### 8. Combine Predictions with Business Judgment

Model outputs should support business decisions rather than automatically determine customer treatment.

Retention teams should consider customer context, operational costs, and the effectiveness of previous retention actions.

---

## 14. Model Evaluation and Comparison

Different evaluation metrics were used depending on the analytical task.

### Classification Metrics

| Metric | Purpose |
|---|---|
| Accuracy | Overall prediction correctness |
| Precision | Reliability of positive churn predictions |
| Recall | Ability to identify actual churn customers |
| F1 Score | Balance between precision and recall |
| ROC-AUC | Ability to distinguish between the two classes |
| PR-AUC | Precision-recall performance, particularly useful for imbalanced data |

### Regression Metrics

| Metric | Purpose |
|---|---|
| MAE | Average absolute prediction error |
| RMSE | Error measure that penalizes larger mistakes |
| R² | Explained variation in the target variable |

### Clustering Analysis

K-Means clustering was evaluated by examining:

- Number of customers assigned to each cluster.
- Percentage distribution across clusters.
- Average data usage per cluster.
- Average voice minutes per cluster.
- Average monthly fee per cluster.
- Average support contacts per cluster.
- Average download speed per cluster.

These measurements help understand the differences between customer groups and their potential business relevance.

---

## 15. Technologies and Tools Used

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
| Git | Version control |
| GitHub | Project repository and documentation |

---

## 16. Project Repository Structure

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

The following files are retained in the local project folder and excluded from GitHub because of their size.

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

## 17. How to Run the Project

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
6. Configure file paths if your local folder structure differs.
7. Execute notebook cells in sequence.

**Note:** The dataset and saved model files are not downloaded automatically from GitHub. They must be available locally before running notebook sections that depend on them.

---

## 18. Key Project Outcomes

The project combines three complementary analytical approaches.

| Analytical Task | Selected Approach | Business Purpose |
|---|---|---|
| Churn Classification | Wider MLP | Identify customers at risk of leaving |
| Data Usage Regression | Random Forest Regression | Forecast next-month data consumption |
| Customer Segmentation | K-Means Clustering | Identify groups with similar customer characteristics |

### Final Selected Model Results

| Task | Selected Model | Test Results |
|---|---|---|
| Churn Classification | Wider MLP | Accuracy: 70.15%, Precision: 31.76%, Recall: 64.74%, F1: 42.62%, ROC-AUC: 74.26%, PR-AUC: 41.09% |
| Data Usage Regression | Random Forest Regression | MAE: 4.2888 GB, RMSE: 7.9840 GB, R²: 0.9532 |
| Customer Segmentation | K-Means | 30,000 sampled customers, 4 clusters |

### Important Business Outcomes

- Identified three churn-risk segments with different actual churn rates.
- Evaluated customer prioritization under the 8% review-capacity constraint.
- Identified 4,354 actual churners within the selected 8% test review group.
- Identified 4,132 high-risk customers predicted to exceed their data allowance.
- Observed that data usage distributions were relatively similar across churn-risk segments.
- Identified four customer segments using K-Means clustering.
- Developed business recommendations for retention, plan fit, customer engagement, and service improvement.

---

## 19. Conclusion

The **UC05 Telecom Customer Plan Fit and Retention Analysis** project demonstrates how data analytics, SQL, machine learning, deep learning, regression, and unsupervised learning can be combined to address practical telecommunications business challenges.

We began by loading and understanding the telecom dataset, cleaning and validating customer records, removing duplicate records, and performing exploratory data analysis.

We then prepared relevant features and developed predictive models for two separate business problems.

For churn classification, we selected the Wider MLP model, which achieved 70.15% test accuracy, 64.74% recall, and 41.09% PR-AUC.

For next-month data usage forecasting, we evaluated Linear Regression, Random Forest Regression, and MLP Regression. Random Forest Regression achieved the best reported test results, with an MAE of 4.2888 GB, RMSE of 7.9840 GB, and R² of 0.9532.

We also implemented K-Means clustering on a sample of 30,000 customers using five standardized features. The clustering process identified four customer groups with different usage, subscription spending, support requirements, and network characteristics.

The business analysis identified important churn-risk differences across customer segments. The high-risk segment had an actual churn rate of 38.17%, compared with 14.13% for medium-risk customers and 5.58% for low-risk customers.

We applied the 8% review-capacity constraint to connect churn predictions with a practical retention strategy. In the test review exercise, 8,411 customers were selected, including 4,354 actual churners.

The analysis also identified 4,132 high-risk customers predicted to exceed their current data allowance. Furthermore, data usage distributions were relatively similar across churn-risk segments, demonstrating why churn risk and plan-fit analysis should be considered separately.

Overall, this project connects predictive analytics and customer segmentation with practical business requirements. The results can support better customer retention planning, telecom plan recommendations, targeted customer engagement, and more informed business decisions at NovaLink Mobile.

---

## Team HUB-B2

**Project:** UC05 – Telecom Customer Plan Fit and Retention Analysis

**Business Scenario:** NovaLink Mobile

**Team Members:**
- Madhu Kunchala
- Suman Srinivas
- Manda Lohitha
- Veerapaneni Sreya Angelin
- Mohammad Arfan