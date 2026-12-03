# Shoes Data Analysis Using Python Statistics

## Project Overview
This project focuses on statistical analysis of a Shoes dataset using Python. It includes data cleaning, descriptive statistics, outlier detection, statistical measurements, data visualization, confidence intervals, and hypothesis testing.

The main objective is to understand the dataset using statistical techniques and visualize important patterns.

## Technologies & Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Dataset Information
The project uses a Shoes dataset (`SHOES.csv`).

The analysis focuses on the following numerical columns:
- Stores
- Sales
- Inventory
- Returns

## Project Workflow

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the Shoes CSV dataset using Pandas.
- Explored the dataset.

### 2. Data Cleaning
- Checked missing values.
- Checked data types.
- Identified unique values in the Sales column.
- Removed currency symbols and commas from Sales, Inventory, and Returns columns.
- Converted these columns into integer data types.

### 3. Central Tendency
Calculated the following statistical measures:
- Mean
- Median
- Mode

These measures were calculated for Stores, Sales, Inventory, and Returns.

### 4. Skewness Analysis
- Used KDE plots to understand data distribution.
- Analyzed the distribution of numerical columns.

### 5. Outlier Detection
- Used Boxplots to identify outliers.
- Applied the IQR (Interquartile Range) method.
- Removed detected outlier rows from the dataset.

### 6. Statistical Metrics
Calculated the following:
- Standard Deviation
- Correlation
- Variance
- Percentiles

### 7. Data Visualization
Created different statistical visualizations:
- Histograms
- Scatter Plots
- Pair Plots
- Swarm Plots
- Boxplots
- KDE Plots

### 8. Confidence Interval
Performed confidence interval calculations using the T-distribution for three examples:

- Smartphone Screen Time
- Delivery Time
- Student Study Hours

Calculated:
- Mean
- Standard Deviation
- Degrees of Freedom
- T-Score
- Margin of Error
- Confidence Interval

### 9. Hypothesis Testing
Performed hypothesis testing using two business examples:

1. AutoDrive Components Ltd.
2. FreshBake Foods Pvt. Ltd.

Used:
- Standard Error
- Test Statistic
- Critical Value
- Significance Level (Alpha)
- Hypothesis Decision (H0 / H1)

## Key Learning Outcomes
- Understanding descriptive statistics.
- Handling missing values and data types.
- Detecting and removing outliers.
- Understanding data distribution and skewness.
- Performing statistical calculations.
- Creating statistical visualizations.
- Calculating confidence intervals.
- Understanding hypothesis testing.

## How to Run This Project

1. Clone this repository:

   `git clone YOUR_GITHUB_REPOSITORY_URL`

2. Install the required libraries:

   `pip install pandas numpy matplotlib seaborn scipy jupyter`

3. Open Jupyter Notebook:

   `jupyter notebook`

4. Open `Statistics(Shoes).ipynb`.

5. Make sure the `SHOES.csv` dataset is available in the correct Datasets folder.

6. Run all notebook cells.

## Project Type
Python | Statistics | Data Analysis | Exploratory Data Analysis (EDA)

## Author
BCA Graduate | Python & Data Analytics Learner
