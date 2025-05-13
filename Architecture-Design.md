# Design
## Views

![Screenshot 2025-02-13 083036](https://github.com/user-attachments/assets/326ec8c1-b3f0-4cb1-9a70-76a0ed6e99f1)
![Screenshot 2025-02-13 083140](https://github.com/user-attachments/assets/440bca83-b590-4d67-a4e1-67bf1cf95e05)
![Screenshot 2025-02-13 083211](https://github.com/user-attachments/assets/a16b6456-3f40-49e9-8e6f-fd7e42208bb3)

## Website Architecture diagram


# Languages/Frameworks/Libraries/Services/APIs:
## Technology Stack:
* Frontend: HTML, CSS, Flask
* Backend: JavaScript, PHP, Python
* Database: Amazon DynamoDB
* AI Processing: Amazon Web Services (AWS)
* Data Processing: ARIMA (Autoregressive Integrated Moving Average), Pandas, scipy, Pydantic,Chart.js
* Package Manager: Node Package Manager (NPM), PIP, Composer


### 1. User Interface Layer (UI)
* Technology: HTML, CSS, React.js
* Purpose: This markup language is responsible for establishing the web application and its contents. It is supported by CSS, a style sheet language, for enhancing the appearance of the webpages. For extra support, we will be using the React.js framework to build more dynamic interfaces.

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
* Budget reallocation *AI Agent.
* Spending trend interpreter *AI Agent.


### 2. Financial Statement Analysis
* Technology: AWS, TensorFlow, Pandas, PapaParse, scikit-learn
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
* Technology: MySQL, JSON, PHP
* Purpose: Store the user's account information, financial data, transactions, uploaded files, and bank account information (if possible).

Structure:

* Financial Statement Storage: Stored as single pdf documents in BLOB (Binary Large Object) format.
* Metadata: Stores information such as the Account holder's full name, address, total income, assets, liability, and other relevant details.
* Expected Costs: Uses the data to predict upcoming bills, taxes, or the rate at which the user spends over their budget limit. 
* Monthly Summaries: Provides the user with a monthly overview of all their economic activity, as referenced by the data.

### 4. Future Income Prediction
* Technology: AWS, TensorFlow, Chart.js, Pandas
* Purpose: Estimates the user's total income, monthly mortgage, medical bills, car insurance deductibles, and other expenses. Then uses that result to predict the user's future budget progression.

Steps:

1. Retrieve Data: Reads from within database for financial statistics.
2. Estimate Costs: Calculates total wages, expenses, and liability.
3. Identify Spending Habits: TensorFlow frameworks and the Pandas library can detect patterns from the nature of the data.
4. Guess Solution: Uses Generative AI solutions from AWS to generate results for the user's request.
5. Output: Returns advice for user in text on the best approaches to improving their economic standing.
6. Showcase Predicted Outcomes: Presents the rate at which the user's income grows or declines, then shows how it could change if they conform to the advice. This is presented by a graph or various models with Chart.js. 

### 5. Financial Advice and Tips
* Technology: AWS
* Purpose: Provides the user with advice on how they can save money, minimize liability, gain equity, and decide which investment plans will benefit them the best.

Generative AI
* Investment Options: Offers less expensive options for products that the user can afford, such as food, clothing, office supplies, streaming service subscriptions, and more. AWS could also offer products sold on the Amazon online store.
* Smart Saving Tips: Gives the best advice for the user to save money and reduce debt for future reference.

### 6. Work Flow

1. Sign in/Sign up
2. If new account is created, you are asked to enter monthly income, overall budget, and daily expenses.
3. View financial estimates and data charts on dashboard page.
4. Choose preference on which type of recorded expenses to analyze (sorted into different categories).
5. On bottom right corner of the page, you have the option to ask OpenAI to offer free advice for preserving money and other financial needs.
5. For additional details on financial records, you can upload digital paperwork or spreadsheets, which is translated into data and stored in the database by OpenAI.
6. Once finished with session, sign out.

# Task Assignments
* Jessica Babos: Project Manager, Editor, Tester, Analyst, Application Developer. 
* Andrew Hua: Application Developer, Tester, Analyst. 
* Kenneth Riles: Backend developer, Researcher, Tester. 
* Shadi Zgheib: Backend, ML/AI developer, Tester. Search, 
* Zachary Mclaughlin: Full Stack Developer, Framework Tester. 