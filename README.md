# USA Adult Data Analysis

## Overview

This project analyzes the **USA Adult Income Dataset** to explore relationships between demographic features and income levels.  
It includes steps for data cleaning, exploration, and visualization.

## Dataset

The dataset is sourced from the **UCI Machine Learning Repository** ("Adult" dataset).  
It contains information such as:

- Age
- Education
- Work hours
- Occupation
- Capital gain/loss
- Country
- Salary category (`<=50K` or `>50K`)

## Project Workflow

1. **Data Loading**
   - Load the dataset from CSV with appropriate encoding.
2. **Data Cleaning**

   - Rename columns for better readability.
   - Remove unnecessary columns.
   - Handle missing values.
   - Clean annual salary and `capital_gain` fields.

3. **Exploratory Data Analysis (EDA)**

   - Summary statistics and dataset information.
   - Distribution plots for categorical and numerical variables.
   - Insights into salary distribution by demographic factors.

4. **Visualization**

   - Histograms, bar plots, and count plots for better understanding of trends.
   - Comparisons of salary categories across different features.

5. **Insights**
   - Observations on which factors may influence income level.

## Requirements

To run the notebook, install the following Python libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/yourusername/usa-adult-data-analysis.git
```

2. Navigate to the project folder:

```bash
cd usa-adult-data-analysis
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook usa-adult-data-analysis.ipynb
```
