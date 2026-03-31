# Exploratory Data Analysis (EDA) — Iris Dataset

This repository contains a comprehensive Exploratory Data Analysis (EDA) on the classic Iris dataset. The project demonstrates how to load, inspect, summarize, and visualize data using Python's core data science libraries to identify patterns, trends, and summary statistics.

## Project Overview

The main objective of this task is to perform an exploratory analysis on the Iris dataset (`iris.csv`), compute key summary statistics (mean, median, mode, standard deviation), and generate a variety of visualizations to uncover relationships and distributions among the four numerical features: **sepal length**, **sepal width**, **petal length**, and **petal width**.

## Key Features

1. **Data Loading & Inspection:**
   * Loads the Iris dataset (150 rows × 5 columns) using `pandas`.
   * Displays the first few rows, data types, and basic info (`df.info()`).

2. **Summary Statistics:**
   * Computes **Mean**, **Median**, **Mode**, and **Standard Deviation** for all numerical features.
   * Generates a full descriptive statistics summary via `df.describe()`.

3. **Data Visualizations:**
   * **Histograms** — Distribution of each numerical feature.
   * **Boxplots** — Spread and outlier detection across all Iris features.
   * **Scatter Plot** — Relationship between sepal length and petal length.
   * **Correlation Heatmap** — Pairwise correlations among all numerical features.

## Technologies Used

* **Language:** Python
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`

## Repository Structure

* **`Exploratory Data Analysis.ipynb`**: The main Jupyter Notebook containing the full source code for data loading, statistical analysis, and visualization.
* **`iris.csv`**: The Iris dataset used for the analysis.
* **Visualizations:**
  * `histograms.png`: Histograms showing the distribution of each feature.
  * `boxplot.png`: Boxplot of all Iris features for outlier and spread analysis.
  * `scatter.png`: Scatter plot of sepal length vs. petal length.
  * `correlation.png`: Heatmap of pairwise feature correlations.

## How to Run

1. Make sure you have Python installed along with the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
2. Place `iris.csv` in the parent directory (or adjust the path in the notebook).
3. Execute the cells in `Exploratory Data Analysis.ipynb` sequentially to run the analysis and generate the visualizations.
