# Public Investment Preferences and Behavior

---

## Repository Outline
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
- [SciPy Documentation (ANOVA)](https://docs.scipy.org/doc/scipy/reference/stats.html)
- [Statsmodels Documentation](https://www.statsmodels.org/)