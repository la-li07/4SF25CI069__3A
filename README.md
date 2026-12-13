# Milestone 2: Google Play Store EDA & Feature Engineering

## Project Overview
This project performs data cleaning, Exploratory Data Analysis (EDA), and Feature Engineering on the Google Play Store dataset. The objective is to identify patterns in app ratings, installs, pricing, and categories while preparing a clean dataset for further analysis and machine learning.

## Dataset
- **Dataset:** Google Play Store Apps
- **File:** `googleplaystore.csv`
- **Source:** [Google Play Store Dataset](https://raw.githubusercontent.com/krishnaik06/playstore-Dataset/main/googleplaystore.csv)
- **Original Dimensions:** 10,841 rows × 13 columns

## Project Objectives
1. Inspect and understand the raw dataset.
2. Handle missing values, duplicates, incorrect data types, and outliers.
3. Perform univariate, bivariate, and multivariate EDA.
4. Identify meaningful patterns through statistical analysis and visualizations.
5. Create 20 features for further analytics and machine learning.

## Methodology

| Stage | Rows | Columns |
|---|---:|---:|
| Raw Dataset | 10,841 | 13 |
| Cleaned Dataset | 9,659 | 15 |
| Final Engineered Dataset | 9,659 | 35 |

**Key preprocessing steps:**
- Removed corrupted records and duplicate app listings.
- Converted numerical and date columns into appropriate data types.
- Handled missing values using category-based median imputation.
- Identified outliers using IQR and Z-score methods.
- Preserved missing-value indicators for analysis.

## Key EDA Findings
- 92.2% of apps are free, while 7.8% are paid.
- The median app rating is 4.30.
- FAMILY, GAME, and TOOLS are among the most represented categories.
- GAME and COMMUNICATION lead in total installs.
- Paid apps have a slightly higher average rating than free apps.
- Reviews and installs show a strong positive correlation.
- Most apps were updated in 2018.

## Feature Engineering

A total of **20 new features** were created across the following categories:

- **Date & Time:** Update year, month, days since update, and recent update indicator.
- **Mathematical:** Log installs, log reviews, review-to-install ratio, and estimated revenue.
- **Categorical:** Paid status, primary genre, genre count, and Android version.
- **Binning:** Price, install, and rating tiers.
- **Aggregation:** Category app count, median installs, and relative category installs.
- **Domain / ASO:** App name length and engagement quality score.

## Repository Structure

```text
├── googleplaystore.csv
├── googleplaystore_cleaned_featured.csv
└── README.md
```

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy
- Jupyter Notebook

## How to Run

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

Launch the notebook:

```bash
jupyter notebook PlayStore_EDA_Feature_Engineering.ipynb
```

Run all cells to reproduce the analysis and generate the cleaned, feature-engineered dataset.

## Assumptions & Limitations
- The dataset represents a static snapshot from August 2018.
- Install counts are reported in ranges, so estimated revenue is a lower-bound estimate.
- In-app purchases, subscriptions, and advertising revenue are not included.
- Some missing ratings and app sizes were imputed during preprocessing.
