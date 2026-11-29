# Nevin Sachar

**Analytics graduate | Data science, data engineering and cloud | Columbus, OH**

I use data to answer practical business questions: predicting who will act, deciding how to allocate limited resources, and building the pipelines that keep data flowing. This page collects the projects I completed during my B.S. in Analytics.



\---

## Featured: Capstone project

### [Predicting First-Term Completion at the Time of Application](https://github.com/nevin075/Data495CapstoneProject)

Two in three university applicants never complete a class in the term they apply for. I built a model that ranks applicants on the day they apply, so an admissions office can focus outreach where it matters most.

* **Result:** on the three newest start terms, which the model never saw, the top-scored tenth of applicants completed at 64.5% and the bottom tenth at 6.2%, against a 33.7% average (ROC AUC 0.729).
* **Beats a simple rule:** contacting the top 30% reaches 49.6% of eventual completers, against 44.5% for a lookup rule staff could keep in a spreadsheet.
* **Biggest lesson:** the strongest-looking predictor turned out to be data leakage, entered after the application. Finding and removing it mattered more than the choice of algorithm.
* **Also covers:** CRISP-DM process, time-based validation, cross-validation grouped by applicant, probability calibration, a fairness review, and a pilot and monitoring plan.

`Python` `pandas` `scikit-learn` `gradient boosting` `CRISP-DM` `model fairness`

\---

## Machine learning and analytics

|Project|What it shows|Tools|
|-|-|-|
|[Interpretable machine learning for credit approval](https://github.com/nevin075/interpretable-ml-credit-approval)|Compared logistic regression, decision trees, GAMs and gradient boosting, balancing accuracy against explainability|Python, scikit-learn|
|[Monte Carlo simulation for portfolio risk](https://github.com/nevin075/monte-carlo-portfolio-risk)|Simulated a financial portfolio to estimate the range of possible outcomes and downside risk|Python, NumPy|

## Optimization and prescriptive analytics

|Project|What it shows|Tools|
|-|-|-|
|[Production planning optimization](https://github.com/nevin075/production-planning-optimization)|Planned production for a fictional tea company using linear, integer and nonlinear programming, including shadow prices and solver troubleshooting|Python, PuLP, cvxpy|
|[Staff scheduling with integer programming](https://github.com/nevin075/staff-scheduling-optimization)|Minimized hospital nurse staffing cost across shifts while meeting coverage rules|Python, PuLP|

## Data engineering

|Project|What it shows|Tools|
|-|-|-|
|[ETL pipeline into PostgreSQL](https://github.com/nevin075/etl-pipeline-airflow-postgres)|Loaded CSV, JSON and YAML data into PostgreSQL on a schedule, with generated test data, all containerized|Apache Airflow, PostgreSQL, Docker, Faker|
|[Batch pipeline with Spark](https://github.com/nevin075/spark-airflow-pipeline)|Orchestrated Spark processing with Airflow into PostgreSQL, running locally in Docker|Apache Spark, Airflow, PostgreSQL, Docker|

## Cloud and project management

|Project|What it shows|Tools|
|-|-|-|
|[Cloud fundamentals labs](https://github.com/nevin075/cloud-fundamentals-labs)|Provisioned and managed a Compute Engine VM; covered cloud networking, storage, migration strategy, CapEx and OpEx|Google Cloud Platform|
|[IT project management case study](https://github.com/nevin075/it-project-management)|Built a business case (NPV, ROI, payback) and project charter for a bank's remote deposit capture project, plus PMBOK-aligned planning papers|PMBOK, financial analysis|

\---

## Skills

* **Languages and libraries:** Python, pandas, NumPy, scikit-learn, Matplotlib, seaborn, SQL
* **Modeling:** classification, gradient boosting, random forests, interpretable ML, Monte Carlo simulation
* **Optimization:** linear, integer and nonlinear programming (PuLP, cvxpy)
* **Data engineering:** Apache Airflow, Apache Spark, PostgreSQL, Docker
* **Cloud:** Google Cloud Platform (Compute Engine)
* **Practice:** CRISP-DM, data leakage audits, model fairness review, PMBOK project management

## A note on data

Some projects used private data provided for coursework. Those repositories contain code and aggregate results only, never the data itself or any individual records.

