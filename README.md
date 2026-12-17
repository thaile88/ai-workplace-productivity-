[README.md](https://github.com/user-attachments/files/36517345/README.md)
# Predictive Analysis of Workplace Performance Using AI

An exploratory data science project examining associations between AI tool usage, work habits, and a workplace productivity score. The analysis uses Python in Google Colab, exploratory visualizations, and regression-based predictive models.

## Project contents

- `data/` — feature and target CSVs, joined by `Employee_ID`.
- `notebooks/workplace_productivity_analysis.ipynb` — original analysis, with a portable Colab data-loading step.
- `reports/workplace_productivity_presentation.pdf` — project presentation.
- `requirements.txt` — Python package dependencies.

## Methods

Exploratory data analysis, correlation and multicollinearity diagnostics, data preprocessing, linear regression, an interaction-term model, and Ridge regression. Models are evaluated using mean squared error and R².

## Run in Google Colab

1. Open the notebook in Google Colab.
2. Download both CSVs from `data/` in this repository.
3. Run the notebook from the beginning. When prompted by the data-loading cell, upload both CSVs.
4. Continue through the notebook in order.

Google Colab already includes many common libraries; use `requirements.txt` if packages need installation.

## Interpretation and limitations

The observed relationships are **associations, not proof of causation**. Model performance may depend on how the dataset was generated and how features were selected. Some exploratory preprocessing in the original notebook precedes the train/test split; this should be revisited to prevent potential data leakage before treating results as a rigorous out-of-sample benchmark.

See the PDF presentation and notebook for the original figures and results.
