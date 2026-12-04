# Pandas & Data Analysis Portfolio

A collection of practical Python data analysis projects covering data cleaning, exploratory data analysis (EDA), visualization, business questions, and statistical testing.

## Projects

| Notebook | Focus |
|---|---|
| [Employee Attrition Analysis](notebooks/employee-attrition-analysis.ipynb) | Data cleaning, attrition rates, employee segmentation, and dashboard visualization |
| [A/B Test – Recommendation Widget](notebooks/ab-testing-recommendation-widget.ipynb) | Confidence intervals, t-tests, chi-square testing, and distribution checks |
| [Starbucks Promotion Analysis](notebooks/starbucks-promotion-analysis.ipynb) | Purchase rates, IRR, NIR, and segment-level promotion analysis |
| [Black Friday Purchase Behaviour](notebooks/black-friday-purchase-behavior-analysis.ipynb) | Purchase patterns, outliers, and customer-group comparisons |
| [New York Airbnb Analysis](notebooks/new-york-airbnb-analysis.ipynb) | Listings, hosts, neighbourhoods, prices, ratings, and statistical tests |

## Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Jupyter / Google Colab

## Running the notebooks

Open a notebook in GitHub and use **Open in Colab**, or download it and run it in Jupyter. Each notebook begins with the expected dataset filename and setup notes. Dataset files are not bundled here; supply them separately in the runtime.

## Review notes

These are learning/portfolio projects, not production analytics systems. In particular, the employee attrition notebook contains an IQR outlier filter whose two-sided condition should be corrected before relying on its result. The A/B test and promotion analyses should be presented with their assumptions, effect sizes, and business context—not p-values alone. Review the notebook cells and rerun the analyses before using any figures in an interview.

Repository copies retain the original code cells but clear saved outputs and embedded screenshots to reduce file size and encourage reproducible runs.
