# Pandas & Data Analysis Portfolio

A collection of practical Python data analysis projects covering data cleaning, exploratory data analysis (EDA), visualization, business questions, and statistical testing.

## Projects

| Notebook | Focus | Required dataset |
|---|---|---|
| [Employee Attrition Analysis](notebooks/employee-attrition-analysis.ipynb) | Data cleaning, attrition rates, employee segmentation, and dashboard visualization | `employee_attrition_raw.csv` |
| [A/B Test – Recommendation Widget](notebooks/ab-testing-recommendation-widget.ipynb) | Confidence intervals, t-tests, chi-square testing, and distribution checks | `ab_test_recommendation_widget.csv` |
| [Starbucks Promotion Analysis](notebooks/starbucks-promotion-analysis.ipynb) | Purchase rates, IRR, NIR, and segment-level promotion analysis | `starbucks_promotion_training.csv` |
| [Black Friday Purchase Behaviour](notebooks/black-friday-purchase-behavior-analysis.ipynb) | Purchase patterns, outliers, and customer-group comparisons | `purchase_data.csv` |
| [New York Airbnb Analysis](notebooks/new-york-airbnb-analysis.ipynb) | Listings, hosts, neighbourhoods, prices, ratings, and statistical tests | `new_york_listings_2024.csv` |

## Repository structure

```text
pandas_data_analysis/
├── datasets/
│   ├── ab_test_recommendation_widget.csv
│   ├── employee_attrition_raw.csv
│   ├── starbucks_promotion_training.csv
│   ├── purchase_data.csv
│   └── new_york_listings_2024.csv
├── notebooks/
│   └── project notebooks
└── README.md
```

## Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Jupyter / Google Colab

## Running the notebooks

The notebooks load their CSV files from the repository's `datasets/` directory. Clone or download the repository while preserving the `datasets/` and `notebooks/` folders. Open a notebook from `notebooks/` and run its cells from top to bottom.

If you open a notebook directly in Google Colab without cloning the repository, download the corresponding CSV from `datasets/` and upload it to the Colab runtime.

## Review notes

These are learning/portfolio projects, not production analytics systems. In particular, the employee attrition notebook contains an IQR outlier filter whose two-sided condition should be corrected before relying on its result. The A/B test and promotion analyses should be presented with their assumptions, effect sizes, and business context—not p-values alone. Review the notebook cells and rerun the analyses before using any figures in an interview.

Repository copies retain the original code cells but clear saved outputs and embedded screenshots to reduce file size and encourage reproducible runs.

**Dataset upload status:** The `datasets/` directory is created. Add the five CSV files listed above to that directory so the notebooks can run directly from a local clone of this repository.
