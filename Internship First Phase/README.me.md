## **Internship Data Analytics Tasks**

### **Task 1: Car Data Analysis**

#### **Objective:** 

Analyze used car data to understand factors affecting car selling prices and gain insights from the dataset.

#### **Approach:**

Loaded the dataset and performed basic data cleaning. - Converted Car\_Name column to string type. - Explored the dataset structure, including shape and column headers. - Visualized data using: - Scatter plot of Selling\_Price vs Present\_Price by Fuel\_Type. - Histogram of Kms\_Driven to understand distribution. - Box plot of Selling\_Price by Fuel\_Type.

#### **Results \& Insights:**

Identified trends between car selling price and present price. - Observed distribution of kilometers driven, helping understand car usage patterns. - Analyzed how fuel type affects selling price, revealing differences in market value based on fuel.

### **Task 2: Loan Default Prediction**

#### **Objective:** 

Predict whether a loan applicant is likely to default based on loan, income, and credit history.

#### **Approach:**

Loaded the Loan\_Prediction dataset and handled missing values. - Performed data cleaning on numeric and categorical columns. - Applied a rule-based default prediction: - Likely to default if Credit\_History = 0 or LoanAmount > 50% of ApplicantIncome. - Visualized the dataset with count plots, box plots, and distributions.

#### **Results \& Insights:**

Calculated total number of likely defaulters and percentage of high-risk applicants. - Visualized patterns in LoanAmount, ApplicantIncome, and Credit\_History related to defaults. - Found that applicants with no credit history or high loan-to-income ratio have higher risk.

### **Task 3: Bank Churn Analysis**

#### **Objective:**

Identify customers likely to leave the bank in the next two years (churn prediction).

#### **Approach:**

Loaded the Churn\_Modelling dataset. - Performed data cleaning and handled missing values. - Predicted likely churn using age and other relevant features (e.g., tenure, credit history). - Analyzed churn patterns using visualizations: count plots, box plots, and distributions.

#### **Results \& Insights:**

Calculated the number of customers likely to leave and the overall churn percentage. - Found trends showing which customer segments are more likely to churn. - Provided visual insights to help the bank target retention strategies.

Note: All tasks are performed using Python (pandas, matplotlib, seaborn) in Jupyter Notebook, and visualizations are included for better understanding and interpretation.



