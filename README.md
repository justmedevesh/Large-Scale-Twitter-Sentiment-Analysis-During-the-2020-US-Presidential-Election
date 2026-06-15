# Twitter Election Sentiment Analysis

A comprehensive Big Data analysis project examining Twitter sentiment during the US Presidential Election, comparing tweets about Donald Trump and Joe Biden.

## Project Structure

```
Twitter_Election_Analysis_Project/
│
├── data/
│   ├── raw/                          # Original datasets
│   │   ├── hashtag_donaldtrump.csv
│   │   └── hashtag_joebiden.csv
│   ├── processed/                    # Cleaned & transformed data
│   │   ├── processed_twitter_data.parquet
│   │   └── sentiment_twitter_data.parquet
│   └── exports/                      # Tableau & analysis exports
│       ├── candidate_summary.csv
│       ├── sentiment_summary.csv
│       ├── country_summary.csv
│       ├── state_summary.csv
│       ├── source_summary.csv
│       ├── hourly_activity.csv
│       ├── classification_results.csv
│       └── regression_results.csv
│
├── notebooks/
│   ├── 01_Data_Loading.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   ├── 03_Data_Preprocessing.ipynb
│   ├── 04_EDA.ipynb
│   ├── 05_Sentiment_Analysis.ipynb
│   ├── 06_Classification.ipynb
│   ├── 07_Regression.ipynb
│   └── 08_Tableau_Export.ipynb
│
├── tableau/
│   ├── Twitter_Election_Analysis.twbx
│   └── dashboards/
│       ├── dashboard1_candidate_comparison.png
│       ├── dashboard2_sentiment_analysis.png
│       ├── dashboard3_geographic_analysis.png
│       ├── dashboard4_engagement_analysis.png
│       └── dashboard5_machine_learning.png
│
├── report/
│   ├── Final_Report.docx
│   └── Final_Report.pdf
│
├── presentation/
│   └── Project_Presentation.pptx
│
├── requirements.txt
└── README.md
```

## Notebooks

| # | Notebook | Description |
|---|----------|-------------|
| 1 | Data Loading | Load and inspect raw Twitter datasets |
| 2 | Data Cleaning | Handle missing values, duplicates, and data quality |
| 3 | Data Preprocessing | Feature engineering and text preprocessing |
| 4 | EDA | Exploratory Data Analysis with visualizations |
| 5 | Sentiment Analysis | NLP-based sentiment scoring of tweets |
| 6 | Classification | Machine learning classification models |
| 7 | Regression | Regression analysis on engagement metrics |
| 8 | Tableau Export | Prepare and export data for Tableau dashboards |

## Setup

```bash
pip install -r requirements.txt
```

## Tools & Technologies

- **Python** (Pandas, NumPy, Scikit-learn, NLTK/TextBlob)
- **PySpark** for Big Data processing
- **Tableau** for interactive dashboards
- **Jupyter Notebooks** for analysis workflow
