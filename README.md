# Public Investment Preferences and Behavior

## Repository Outline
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

## Reference
- [Financial Trends and Behaviour Dataset (Kaggle)](https://faculty.haas.berkeley.edu/odean/papers%20current%20versions/behavior%20of%20individual%20investors.pdf?utm_source=chatgpt.com)
- [The Behavior of Individual Investors – Barber & Odean (PDF)](https://faculty.haas.berkeley.edu/odean/papers%20current%20versions/behavior%20of%20individual%20investors.pdf?utm_source=chatgpt.com)
- [Handbook of the Economics of Finance – Investor Behavior Overview](https://ideas.repec.org/h/eee/finchp/2-b-1533-1570.html?utm_source=chatgpt.com)
* [A Study on Investors’ Preference for Investment (Thesis PDF)](https://s3-ap-southeast-1.amazonaws.com/gtusitecirculars/uploads/Thesis%20-%20Vikrant%20Vala%20-%20149997292016_637627.pdf?utm_source=chatgpt.com)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Seaborn Documentation](https://seaborn.pydata.org/)
- [SciPy Stats (ANOVA)](https://docs.scipy.org/doc/scipy/reference/stats.html)
- [Statsmodels Documentation](https://www.statsmodels.org/)
