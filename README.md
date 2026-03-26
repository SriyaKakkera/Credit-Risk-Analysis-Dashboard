# Credit Risk Analysis Dashboard

## Project Background:

The main challenge in giving loans is growing the business without taking too much risk. Approving too many risky customers increases defaults, while being too strict limits revenue. This project focuses on understanding borrower behavior using historical loan data. The goal is to identify what drives loan defaults and segment customers into meaningful risk groups that can support better credit decision making. Using Python for data preparation and Tableau for visualization. This analysis highlights patterns in income, loan burden, credit history, and borrower intent.

## Data Structure:

The dataset used in this project is a single table with all relevant features containing approximately 32,000 loan records.

Key fields include:

- Customer attributes: age, income, employment length, home ownership  
- Loan details: loan amount, interest rate, loan intent, loan grade  
- Credit history: previous default status, credit history length  
- Derived feature: risk_category (Low Risk, Medium Risk, High Risk)

## Executive Summary:

Around 22% of applicants default, which is a significant portion of all borrowers.
The High Risk group clearly stands out, with a much higher tendency to default compared to other customers

Main reasons for loan default are:
- High loan amount relative to income 
- Previous history of not repaying loans 
- Lower loan grades

While most customers fall into the Low Risk segment, a smaller group of high risk borrowers are responsible for a large portion of the defaults. 

## Insights:

- Most of the customers fall into the Low Risk category, with around 17,000 applicants, followed by Medium Risk (approximately 8.8K) and High Risk (approximately 6.2K).
- When we look at defaults across these groups, a clear pattern emerges. High Risk customers contribute a disproportionately large share of defaults compared to their size, while Low Risk customers show significantly lower default rates.
- One of the strongest patterns in the data is around loan burden. Customers whose loan amount exceeds roughly 40% of their income are much more likely to default.
- Default behavior also varies depending on why the loan was taken. Certain loan intents, such as personal or medical loans, tend to show higher default levels compared to others.
- This indicates that not all loans carry the same level of risk. Some loan purposes are more uncertain, which increases the chance of default. 

## Recommendations:

- Prioritize approvals for Low and Medium Risk customers, and apply strict validation for High Risk applicants.
- Flag or reject applications where loan exceeds 40% of income, as this is a clear tipping point for default risk.  
- Apply differentiated interest rates based on risk category and loan grade. 
- Monitor high risk borrowers closely after loan approval and take action early if issues arise.

## Caveats and Assumptions:

- The risk categories were created based on simple business rules (loan burden, credit history, loan grade). This is not a predictive model, so the classification is directional rather than exact.
- The dataset does not include external factors like economic conditions, job stability changes, or market trends, which can also influence a customer’s ability to repay.
- This analysis is based on a single snapshot of data. It does not track how customer behavior changes over time.
- Income data is highly skewed, with a few very high income outliers. A log scale was used in the visualization to make patterns more visible.
- Some missing values like employment length and interest rate were filled using median values, which may slightly reduce real world variation.

## Dashboard:

Link: https://public.tableau.com/app/profile/sriya.kakkera/viz/Credit-Risk-Analysis-Dashboard/Dashboard1?publish=yes 
