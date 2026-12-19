# Salifort Motors — Employee Turnover Prediction

**Google Advanced Data Analytics Professional Certificate | Capstone Project**

## Project overview

This project uses a fictional business scenario provided through the Google Advanced Data Analytics Professional Certificate: Salifort Motors' HR team wants to understand employee turnover and identify opportunities to improve retention. I analyzed employee records, built and evaluated classification models, and translated the findings into business recommendations.

The project follows the **PACE framework**: Plan, Analyze, Construct, and Execute.

## Business questions

- Which employee characteristics are associated with turnover?
- How effectively can Decision Tree and Random Forest models distinguish employees who left from those who stayed?
- What further investigations could help HR develop and evaluate retention initiatives?

## Dataset and approach

The dataset contains **14,999 employee records and 10 original columns**. After removing duplicate records, **11,991 records** remained for analysis.

The workflow includes data inspection and cleaning, exploratory data analysis (EDA), data visualization, feature engineering, stratified train/test splitting, Decision Tree and Random Forest classification, hyperparameter tuning with cross-validation, and model evaluation.

A second modeling round was conducted to investigate whether similar performance could be maintained using a modified feature set. The strong initial results also raised questions about potential data leakage and the practical availability of certain employee characteristics.

To investigate a simpler representation of employee workload, the continuous variable `average_monthly_hours` was transformed into a binary feature called `overworked`.

Employees working more than 175 hours per month were assigned a value of 1, while employees working 175 hours or fewer were assigned a value of 0. The original numerical variable was then removed from the modified feature set.

The purpose of this transformation was to evaluate whether a simpler, more interpretable measure of employee workload could maintain strong predictive performance.

This illustrates an important feature-engineering consideration: **balancing predictive performance, interpretability, and practical business usefulness rather than focusing exclusively on maximizing model performance.**

Additionally, `satisfaction_level` was removed because employee satisfaction information might not always be available when making future turnover predictions.

## Key findings

- Employees with **low performance evaluations and 160 or fewer monthly working hours** had approximately **52.8% turnover**.
- Employees with **high evaluations and more than 200 monthly working hours** had approximately **31.7% turnover**.
- EDA showed elevated turnover around **four years of tenure**, warranting further investigation into career progression, compensation, and employee experiences.
- Across the Round 2 tree-based models, the most influential features were `last_evaluation`, `number_project`, `tenure`, and `overworked`.

These are observed associations and predictive relationships, **not evidence that the features cause employee departures**.

## Model results

**Random Forest — Round 2** was selected from the modified-feature models using cross-validation ROC-AUC as the primary selection metric. Although the original Round 1 models had stronger cross-validation ROC-AUC, the modified model retained strong performance with a simpler feature set.

| Metric | Selected Random Forest (Round 2), held-out test set |
|---|---:|
| ROC-AUC | **0.9685** |
| Recall | **90.36%** |
| Precision | 87.04% |
| F1-score | 88.67% |
| Accuracy | 96.16% |

The model correctly identified approximately **90% of employees who left** in the held-out test set. Results have **not** been validated on new, later-in-time employee data or in a real-world deployment.

## Business recommendations

The analysis identified several areas for further investigation, including employee workload, project assignments, performance evaluations, compensation, and tenure. Particular attention should be given to elevated turnover around four years of tenure.

Further investigation could examine whether career advancement opportunities, employee recognition, workload expectations, or other workplace conditions help explain the observed turnover patterns.

Findings from these investigations could guide targeted retention initiatives and identify opportunities for additional feature engineering, model retraining, and validation using newly collected data.

Predictive results should support responsible HR investigations and employee-focused improvements rather than automated or punitive employment decisions.

## Repository files

| File | Purpose |
|---|---|
| [`Salifort_Employee_Turnover_Prediction_Portfolio.ipynb`](Salifort_Employee_Turnover_Prediction_Portfolio.ipynb) | Complete notebook with code, saved charts, tables, model evaluation, and recommendations |
| [`HR_capstone_dataset.csv`](HR_capstone_dataset.csv) | Employee data used in the analysis |
| [`requirements.txt`](requirements.txt) | Python package dependencies |
| [`Salifort_Motors_Executive_Summary_GitHub.pdf`](Salifort_Motors_Executive_Summary_GitHub.pdf) | One-page executive summary of model results and business recommendations |

## How to reproduce the analysis

1. Download or clone this repository and open its folder in a Python/Jupyter environment.
2. Install the required libraries:
   ```bash
   python -m pip install -r requirements.txt
   ```
3. Open `Salifort_Employee_Turnover_Prediction_Portfolio.ipynb` in Jupyter.
4. Set the working directory to the repository folder (containing `HR_capstone_dataset.csv`) and run the notebook cells in order.

The notebook loads `HR_capstone_dataset.csv` using a relative filename and uses `./` as the model-saving directory. That directory must be writable when executing cells that save models. The uploaded notebook contains saved outputs for viewing on GitHub without running Python. **A clean, start-to-finish run in a separate environment has not yet been independently verified**; package versions are not pinned in the current `requirements.txt`.

## Attribution and resources

This analysis was completed as part of the **Google Advanced Data Analytics Professional Certificate Capstone**. The Salifort Motors case study, dataset, and project framework were supplied through the program.

- [Google Advanced Data Analytics Capstone](https://www.coursera.org/learn/google-advanced-data-analytics-capstone)
- [Dataset reference: HR Analytics and Job Prediction on Kaggle](https://www.kaggle.com/datasets/mfaisalqureshi/hr-analytics-and-job-prediction)

ChatGPT was used as a supplementary AI resource during the development and review of this project.
