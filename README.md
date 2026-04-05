# Public Investment Preferences and Behavior

## Repository Outline
1. README.md - Penjelasan gambaran umum project
2. public_investment_references_and_behavior.ipynb - Notebook yang berisi pengolahan data dengan python
3. dataset.csv - Dataset yang akan dianalisa

## Problem Background
Di tengah kondisi ekonomi Indonesia yang tidak stabil menyebabkan banyaknya gelombang PHK dan menurunnya daya beli masyarakat. Situasi ini membuat pengelolaan keuangan menjadi sangat penting. Salah satu cara untuk menjaga kestabilan keuangan adalah dengan berinvestasi. Namun, banyak masyarakat yang masih awam mengenai instrumen investasi yang sesuai dengan kondisi keuangan mereka. Maka dari itu, diperlukan analisis lebih lanjut mengenai preferensi investasi, tujuan keuangan, serta faktor yang memengaruhi keputusan investasi masyarakat.

## Project Output
Output dari project ini adalah Analisis Eksploratif Data (EDA) mengenai perilaku dan preferensi investasi masyarakat menggunakan python serta dashboard visualisasi interaktif yang menampilkan insight utama seperti distribusi instrumen investasi, profil investor, tujuan keuangan, durasi investasi, dan sumber informasi. 

## Data
Dataset yang dipakai: https://www.kaggle.com/datasets/ankityadav005/financial-trends-and-behaviour. Dataset ini memiliki 24 kolom dan 12000 data, tidak memiliki missing values tetapi banyak data duplikat.

## Method
- Analisis deskriptif (mean, distribusi usia, proporsi investor aktif)
- Visualisasi data (countplot, pie chart, distribusi ranking)
- Uji statistik (ANOVA untuk melihat perbedaan usia berdasarkan tujuan investasi)
- Analisis proporsi dan korelasi sederhana antar variabel

## Stacks
- Python
- Pandas
- NumPy 
- Matplotlib & Seaborn 
- SciPy / Statsmodels (uji statistik ANOVA)
- Jupyter Notebook (environment analisis)
- Vscode
- Tableau

## Dashboard
- [Tableau](https://public.tableau.com/shared/Z7ZJ92TZY?:display_count=n&:origin=viz_share_link)

## Reference
- [Financial Trends and Behaviour Dataset (Kaggle)](https://faculty.haas.berkeley.edu/odean/papers%20current%20versions/behavior%20of%20individual%20investors.pdf?utm_source=chatgpt.com)
- [The Behavior of Individual Investors – Barber & Odean (PDF)](https://faculty.haas.berkeley.edu/odean/papers%20current%20versions/behavior%20of%20individual%20investors.pdf?utm_source=chatgpt.com)
- [Handbook of the Economics of Finance – Investor Behavior Overview](https://ideas.repec.org/h/eee/finchp/2-b-1533-1570.html?utm_source=chatgpt.com)
* [A Study on Investors’ Preference for Investment (Thesis PDF)](https://s3-ap-southeast-1.amazonaws.com/gtusitecirculars/uploads/Thesis%20-%20Vikrant%20Vala%20-%20149997292016_637627.pdf?utm_source=chatgpt.com)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Seaborn Documentation](https://seaborn.pydata.org/)
- [SciPy Stats (ANOVA)](https://docs.scipy.org/doc/scipy/reference/stats.html)
- [Statsmodels Documentation](https://www.statsmodels.org/)