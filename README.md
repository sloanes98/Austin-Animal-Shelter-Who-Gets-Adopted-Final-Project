# Who Gets Adopted? 

Exploring animal adoption disparities and predictive model fairness using historical Austin Animal Center data.

**Course:** I 310D – Introduction to Human-Centered Data Science

**Institution:** The University of Texas at Austin

## Project Overview
This project analyzes the relationship between animal characteristics (cats and dogs) and adoption outcomes at the Austin Animal Center. Through exploratory data analysis, machine learning, and fairness evaluation, we aim to identify disparities in adoption outcomes and assess whether predictive models can support shelter decision-making.

## Data Set
City of Austin. (2025). Austin Animal Center Outcomes (10/01/2013 to 05/05/2025) [Data set]. City of Austin Open Data Portal. https://data.austintexas.gov/d/9t4d-g238

## Repository Contents

- `01_data_cleaning.ipynb`: Data cleaning, preprocessing, and saving.
- `02_model_and_charts.ipynb`: Exploratory data analysis, predictive modeling, model performance evaluation, visualizations, and fairness analysis.

## Methodology
- Data loading and cleaning
- Exploratory data analysis and visualization (bar charts)
- Logistic regression model
- Majority-class baseline comparison
- Fairness analysis

## Tools
- Google Colab
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

# Instructions for Reproducing the Analysis
1. Download both Jupyter notebooks (01_data_cleaning.ipynb & 02_model_and_charts.ipynb)
2. Download the original Austin Animal Center Outcomes dataset from the City of Austin Open Data Portal (linked above)
3. Open 01_data_cleaning.ipynb  in Google Colab and upload the original dataset to the notebook's environment
4. Execute all code cells (run all button) to clean and preprocess the original dataset
5. Download the resulting cleaned dataset (aac_dogs_cats_clean.csv)
6. Open 02_model_and_charts.ipynb in Google Colab, upload the cleaned dataset into the notebook’s environment, and execute all code cells (run all button) to reproduce the visualizations, logistic regression model, and fairness evaluation

