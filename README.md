# Caffeine & Deadlines

## Project Overview

This project investigates the relationship between academic workload and personal Starbucks coffee purchasing behavior during the Fall 2026 semester.

The analysis covers September 28 to December 20, 2026, including 84 observation days and 109 recorded coffee purchases.

## Motivation

As a university student, I wanted to understand whether my academic responsibilities, particularly exams and project deadlines, are associated with changes in my coffee purchasing habits.

## Research Question

How is academic workload associated with daily Starbucks coffee purchases, and can academic schedule information help predict purchasing behavior?

## Data Sources

- Personal Starbucks account history
- Personal university examination schedule
- Quiz, project and case study deadlines
- Manually recorded and verified coffee purchase information

## Dataset

- Observation period: September 28 – December 20, 2026
- Total observation days: 84
- Total recorded coffee purchases: 109
- Target variable: Total_Coffee

Both paid and free coffees are included in the analysis.

## Research Hypotheses

- H1: Daily coffee purchases are higher on exam days.
- H2: The number of upcoming exams within seven days is positively associated with daily coffee purchases.
- H3: Daily coffee purchases are higher on project deadline days.

The initial research plan included transaction timing. The final analysis focuses on daily purchase counts and academic workload instead.

## Methodology

1. Data collection
2. Data cleaning and preprocessing
3. Feature engineering
4. Exploratory data analysis
5. Data visualization
6. Statistical hypothesis testing
7. Machine learning
8. Model evaluation and interpretation

## Hypothesis Testing Results

A significance level of 0.05 was used.

| Hypothesis | Statistical Test | P-value | Result |
|---|---|---:|---|
| H1 | Welch's t-test | 0.0090 | Supported |
| H2 | Pearson correlation | 0.2206 | Not supported |
| H3 | Welch's t-test | 0.5980 | Not supported |

Average daily coffee purchases were 1.83 on exam days and 1.15 on non-exam days, representing an increase of approximately 59%.

Only the first hypothesis was statistically supported.

## Machine Learning

Three models were evaluated to predict daily coffee purchases:

- Baseline Model
- Linear Regression
- Random Forest Regression

The following features were used:

- Midterm_Count
- Quiz_Count
- Project_Count
- Case_Study_Count
- Upcoming_Exams_7D
- Weekend

A chronological train-test split was applied to preserve the temporal structure of the dataset.

- Training observations: 67
- Testing observations: 17

## Model Performance

| Model | MAE | RMSE | R-squared |
|---|---:|---:|---:|
| Baseline | 1.1054 | 1.2477 | -0.0611 |
| Linear Regression | 0.8699 | 1.0986 | 0.1774 |
| Random Forest | 0.8854 | 1.1452 | 0.1061 |

Linear Regression achieved the best performance among the evaluated models, reducing MAE by approximately 21.3% compared with the baseline.

However, the relatively low R-squared values indicate limited predictive performance.

### Model Performance Comparison

![Model Performance](figures/model_performance_comparison.png)

### Actual vs. Predicted Coffee Purchases

![Actual vs Predicted](figures/actual_vs_predicted.png)

## Key Findings

- Coffee purchases were significantly higher on exam days.
- Upcoming exams showed a weak and statistically insignificant positive correlation with daily coffee purchases.
- Project deadlines did not show a statistically significant positive relationship with coffee purchases.
- Weekend was the most important feature in the Random Forest model.
- Linear Regression performed better than the baseline and Random Forest models on the test set.

## Repository Structure

| File | Description |
|---|---|
| 01_data_cleaning.ipynb | Data cleaning and feature engineering |
| 02_exploratory_analysis.ipynb | Exploratory analysis and visualizations |
| 03_hypothesis_testing.ipynb | Statistical hypothesis testing |
| 04_machine_learning.ipynb | Predictive modeling and evaluation |
| coffee_academic_updated.csv | Coffee purchase data |
| academic_events_updated.csv | Academic event data |
| analysis_dataset.csv | Processed dataset |
| hypothesis_results.csv | Statistical test results |
| model_results.csv | Model performance metrics |
| prediction_results.csv | Actual and predicted values |
| figures/ | Project visualizations |

## How to Run

Download the notebooks and CSV files from this repository.

Run the notebooks in numerical order using Google Colab or Jupyter Notebook. Make sure the required CSV files are available in the working directory.

## Limitations

- The dataset represents one student's purchasing behavior over a limited period.
- Starbucks records may not capture all coffee purchases or actual caffeine consumption.
- Some purchases may include coffee bought for other people.
- Only five project deadline days were available for hypothesis testing.
- Daily observations may not be fully independent.
- External factors such as sleep, stress, campus attendance and social activities were not directly measured.
- The small testing dataset limits the reliability of model comparisons.
- Linear Regression produced one negative prediction, highlighting a limitation when modeling non-negative count data.
- Statistical associations do not establish causation.

## Conclusion

The findings suggest that exam days are associated with higher coffee purchases. However, academic workload alone does not fully explain daily purchasing behavior.

Although Linear Regression improved prediction performance compared with the baseline, additional behavioral variables and a larger dataset would be necessary to develop a more reliable predictive model.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Scikit-learn
- Google Colab
- GitHub

## Project Status

Data collection, preprocessing, exploratory analysis, hypothesis testing and machine learning analysis completed.

