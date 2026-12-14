# Who Pays for Healthcare?

### Insurance, Out-of-Pocket Spending, and Cost-Related Delayed Care in the 2024 MEPS

**Author:** Deborah Chen  
**Institution:** Carnegie Mellon University, Heinz College  
**Project:** Exploratory Data Analysis and Visualization | December 2026

## Project Overview

This project explores healthcare financing, insurance coverage, and financial barriers to healthcare access in the United States using the 2024 Medical Expenditure Panel Survey (MEPS).

## Research Questions

- How are healthcare expenditures distributed across different payment sources?
- How does out-of-pocket spending vary across expenditure, insurance, and income groups?
- Is insurance coverage associated with cost-related delayed medical care?

## Dataset

- **Source:** 2024 Medical Expenditure Panel Survey (MEPS), HC-256
- **Observations:** 19,140 individuals
- **Original variables:** 1,615
- **Data provider:** Agency for Healthcare Research and Quality (AHRQ)

[Access the original dataset](https://meps.ahrq.gov/mepsweb/data_stats/download_data_files_detail.jsp?cboPufNumber=HC-256&prfricon=yes)

## Methodology

- **Data Processing:** Excel-to-Parquet conversion, variable selection, categorical encoding, data validation, and missing value handling.
- **Exploratory Data Analysis:** Healthcare expenditure distributions, payment composition, spending deciles, and subgroup comparisons.
- **Data Visualization:** Stacked area charts, boxplots, distribution plots, and heatmaps.
- **Statistical Analysis:** Chi-square tests, Cramér’s V, logistic regression, adjusted predicted probabilities, and confidence intervals.

## Key Findings

- **Healthcare affordability:** Individuals in the highest expenditure decile paid a smaller proportion of their medical expenses out of pocket, but substantially more in absolute dollars.
- **Insurance coverage:** 18.1% of uninsured respondents reported cost-related delayed care, compared with 5.9% of insured respondents.
- **Adjusted insurance gap:** Among adults aged 18–64, the estimated difference in delayed-care probability remained 8.4 percentage points after adjusting for age and poverty (95% CI: 6.2–10.7 percentage points).

## Tools & Technologies

Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · statsmodels · Parquet · Jupyter Notebook

## Policy and Business Implications

The findings highlight the importance of evaluating healthcare affordability through both absolute out-of-pocket costs and insurance coverage. This analysis provides insights relevant to healthcare financing, insurance analytics, health economics, and healthcare access.

## Limitations

This project uses unweighted observational survey data. Results describe associations within the analytical sample and should not be interpreted as nationally representative estimates or causal effects.

## AI Assistance

ChatGPT assisted with narrative refinement and selected visualization design choices. The author reviewed and verified the analysis and interpretations.
