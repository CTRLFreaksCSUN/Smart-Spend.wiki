# Design
## Views


## Website Architecture diagram


# Languages/Frameworks/Libraries/Services/APIs:
## Technology Stack:
* Frontend: HTML 
* Backend: JavaScript, PHP
* Database: MySQL/MongoDB
* AI Processing: Amazon Web Services (AWS)
* Data Processing: TensorFlow, Chart.js, Pandas, PapaParse, mpld3 (matlabplot)
* Package Manager: Node Package Manager (NPM)


### 1. User Interface Layer (UI)
* Technology: 
* Purpose: 

Main Features:
* Automatically categorize transactions using AI.
* Detect recurring expenses and subscriptions.
* AI-generated budget recommendations based on spending habits.
* Predictive analysis for upcoming expenses.
* Alerts for overspending or approaching budget limits.
* Manual entry options for cash expenses.
* AI-generated reports on spending trends.
* Custom dashboards with graphs and charts.
* Smart saving tips
* Payment reminders for upcoming bills.

### 2. Financial Statement Analysis
* Technology: AWS, TensorFlow, Pandas, PapaParse
* Purpose: Read/extract data gathered from financial paperwork (bank statements, IRS 1040/1099 forms, W-2 forms, invoices, etc..).

Amazon Textract API:
* Electronic Document (E-doc) Scanning: Able to process and interpret raw text data from pdf documents using Machine Learning algorithms.
* Optical Character Recognition: Includes the addition of understanding handwriting and foreign language translation.
* Fallback: If e-text analysis fails, then it yields inaccurate results or the scan preemptively stops itself before any more problems arise. 

Data and Resource Management (TensorFlow):
* Categorizing Transactions: Classifies transactions into either bank fees, loan payments, college tuition, medical bills, groceries, or other types of expenses.
* Modeling Visual Charts and Graphs: Uses the mpld3 JavaScript library to convert Matplotlib presentations into JSON format for viewing. Also uses the Chart.js module for more attractive features.

CSV Data Parsing:
* Pandas and PapaParse: Auxiliary libraries to gather data from CSV files (Excel spreadsheets) by converting them to JSON format.
* Data Integrity: Verifies that financial data is accurate, reliable and cannot be altered by outside parties.

### 3. Internal Database
* Technology: MySQL/MongoDB, JSON, PHP
* Purpose: Store the user's account information, financial data, transactions, uploaded files, and bank account information (if possible).

Structure:

* Financial Statement Storage: Stored as single pdf documents in BLOB (Binary Large Object) format.
* Metadata: Stores information such as the Account holder's full name, address, total income, assets, liability, and other relevant details.
* Expected Costs: Uses the data to predict upcoming bills, taxes, or the rate at which the user spends over their budget limit. 
* Monthly Summaries: Provides the user with a monthly overview of all their economic activity, as referenced by the data.

### 4. Future Income Prediction
* Technology: AWS, TensorFlow, Chart.js, Pandas, PapaParse
* Purpose: Estimates the user's total income, monthly mortgage, medical bills, car insurance deductibles, and other expenses. Then uses that result to predict the user's future budget progression.

### 5. Financial Advice and Tips
* Technology: AWS
* Purpose: Provides the user with advice on how they can save money, minimize liability, gain equity, and decide which investment plans will benefit them the best.

### 6. Work Flow
Steps:


# Task Assignments
* Jessica Babos: Project Manager, Editor, Tester, Analyst, Application Developer. 
* Andrew Hua: Application Developer, Tester, Analyst. 
* Kenneth Riles: Backend developer, Researcher, Tester. 
* Shadi Zgheib: Backend, ML/AI developer, Tester. Search, 
* Zachary Mclaughlin: Full Stack Developer, Framework Tester. 