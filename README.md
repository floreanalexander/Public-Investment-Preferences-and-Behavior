# Public Investment Preferences and Behavior

---

## Repository Outline
<<<<<<< HEAD
```text
1. README.md  
   Overview and general explanation of the project.

2. analysis.ipynb  
   Notebook containing data processing and analysis using Python.

3. dataset.csv  
   Dataset used for the analysis.
```

---

## Problem Background
In the midst of Indonesia's unstable economic conditions, marked by layoffs and declining purchasing power, financial management has become increasingly important. Investment is one of the key strategies to maintain financial stability.

However, many individuals still lack understanding of suitable investment instruments based on their financial conditions. Therefore, further analysis is needed to understand investment preferences, financial goals, and the factors influencing investment decisions.

---

## Objective
- Identify the most preferred investment instruments among investors.
- Analyze the relationship between demographic factors (such as age and gender) and investment behavior.
- Examine investment duration, monitoring habits, and information sources used by investors.
- Evaluate factors that influence investment decisions and financial objectives.
- Provide data-driven insights and recommendations to help individuals make more informed and strategic investment decisions.

---

## Project Output
This project produces an Exploratory Data Analysis (EDA) of public investment behavior and preferences using Python, along with an interactive dashboard that highlights key insights such as:
- Distribution of investment instruments.
- Investor demographics.
- Financial goals.
- Investment duration.
- Information sources.

---

## Data
The dataset contains **24 columns and 12,000 records**. There are no missing values, but a significant number of duplicate records were identified and handled during data cleaning. Columns included in the dataset:
- `gender`: Respondent's gender.
- `age`: Respondent's age.
- `Investment_Avenues`: Whether the respondent invests or not.
- `Mutual_Funds`: Ranking of mutual funds among investment instruments.
- `Equity_Market`: Ranking of equity market among investment instruments.
- `Debentures`: Ranking of debentures among investment instruments.
- `Government_Bonds`: Ranking of government bonds among investment instruments.
- `Fixed_Deposits`: Ranking of fixed deposits among investment instruments.
- `PPF`: Ranking of Public Provident Fund among investment instruments.
- `Gold`: Ranking of gold among investment instruments.
- `Stock_Marktet`: Whether the respondent invests in the stock market.
- `Factor`: Factors influencing investment decisions.
- `Objective`: Primary investment objective.
- `Purpose`: Long-term financial goal.
- `Duration`: Investment duration.
- `Invest_Monitor`: Frequency of monitoring investments.
- `Expect`: Expected returns.
- `Avenue`: Preferred investment instrument.
- `What are your savings objectives?`: Type of financial needs / savings goals.
- `Reason_Equity`: Reason for choosing equity.
- `Reason_Mutual`: Reason for choosing mutual funds.
- `Reason_Bonds`: Reason for choosing bonds.
- `Reason_FD`: Reason for choosing fixed deposits.
- `Source`: Source of investment information.

---

## Method
- Descriptive analysis (mean, age distribution, active investor proportion).
- Data visualization (countplot, pie chart, ranking distribution).
- Statistical testing (ANOVA to analyze age differences across investment objectives).
- Proportion and simple correlation analysis between variables.

---

## Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib & Seaborn
- SciPy (ANOVA testing)
- Jupyter Notebook
- VSCode
- Tableau

---
=======
1. README.md - Provides an overview of the project, including background, objectives, and methodology.
2. public_investment_references_and_behavior.ipynb - Jupyter Notebook containing data processing, analysis, and visualization using Python.
3. dataset.csv - The dataset used for analysis.

## Problem Background
In recent years, Indonesia has faced economic instability characterized by widespread layoffs and declining purchasing power. These conditions highlight the importance of effective financial management. Investment serves as one of the key strategies to maintain and grow financial stability.

However, a significant portion of the population lacks sufficient understanding of investment instruments that align with their financial conditions and goals. This gap underscores the need for a comprehensive analysis of public investment preferences, financial objectives, and the factors influencing investment decisions.

## Project Output
This project delivers an Exploratory Data Analysis (EDA) of public investment behavior and preferences using Python. In addition, it includes an interactive dashboard designed to present key insights in a clear and accessible manner.

The dashboard highlights:
- Distribution of investment instruments
- Investor demographic profiles
- Financial goals and motivations
- Investment time horizons
- Sources of investment information 

## Data
The dataset used in this project is sourced from Kaggle:
https://www.kaggle.com/datasets/ankityadav005/financial-trends-and-behaviour. It consists of 24 columns and approximately 12,000 records. While the dataset does not contain missing values, it includes a considerable number of duplicate entries that require preprocessing.

## Method
The analysis is conducted using the following approaches:
- **Descriptive Analysis**: Summary statistics such as mean, age distribution, and proportion of active investors.
- **Data Visualization**: Count plots, pie charts, and ranking distributions to explore patterns and trends.
- **Statistical Testing**: ANOVA to examine differences in age across various investment goals.
- **Correlation and Proportion Analysis**: Evaluation of relationships between key variables

## Stacks
- Programming Language: Python
- Data Processing: Pandas, NumPy
- Data Visualization: Matplotlib, Seaborn
- Statistical Analysis: SciPy, Statsmodels (ANOVA)
- Development Environment: Jupyter Notebook, Visual Studio Code
- Data Visualization Platform: Tableau

## Dashboard
- [Tableau Dashboard](https://public.tableau.com/shared/Z7ZJ92TZY?:display_count=n&:origin=viz_share_link)
>>>>>>> ee66e67d2957f59e37405d872ddbee81c3c0d391

## Dashboard
- [Tableau Dashboard](https://public.tableau.com/shared/Z7ZJ92TZY?:display_count=n&:origin=viz_share_link)

---

## References
- [Financial Trends and Behaviour Dataset (Kaggle)](https://www.kaggle.com/datasets/ankityadav005/financial-trends-and-behaviour)
- [The Behavior of Individual Investors – Barber & Odean](https://faculty.haas.berkeley.edu/odean/papers%20current%20versions/behavior%20of%20individual%20investors.pdf)
- [Handbook of the Economics of Finance – Investor Behavior](https://ideas.repec.org/h/eee/finchp/2-b-1533-1570.html)
- [Investor Preference Study (Thesis)](https://s3-ap-southeast-1.amazonaws.com/gtusitecirculars/uploads/Thesis%20-%20Vikrant%20Vala%20-%20149997292016_637627.pdf)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Seaborn Documentation](https://seaborn.pydata.org/)
<<<<<<< HEAD
- [SciPy Documentation (ANOVA)](https://docs.scipy.org/doc/scipy/reference/stats.html)
- [Statsmodels Documentation](https://www.statsmodels.org/)
=======
- [SciPy Stats (ANOVA)](https://docs.scipy.org/doc/scipy/reference/stats.html)
- [Statsmodels Documentation](https://www.statsmodels.org/)
>>>>>>> ee66e67d2957f59e37405d872ddbee81c3c0d391
