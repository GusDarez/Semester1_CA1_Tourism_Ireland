# Air and Sea Travel Analysis – Ireland

## Project Overview

This project analyzes international passenger arrivals to the Republic of Ireland using air and sea travel data. The objective is to explore tourism trends, identify patterns, and evaluate the impact of the COVID-19 pandemic on international mobility.

The analysis uses datasets from the Central Statistics Office (CSO) of Ireland covering the period from 2010 to 2024. Data analytics, statistical analysis, and machine learning techniques are applied to understand how travel patterns evolved before, during, and after the pandemic.

---

## Dataset

Source: Central Statistics Office (CSO) – Air and Sea Travel Statistics.

The dataset includes:

- Monthly international arrivals and departures  
- Mode of transport (Air / Sea)  
- Travel direction  
- Time variables (Year and Month)

Key characteristics:

| Feature | Description |
|--------|-------------|
| Time Range | 2010 – 2024 |
| Observations | ~1000 records |
| Transport Modes | Air / Sea |
| Variables | Time, Direction, Mode, Passenger Volume |

---

## Technologies Used

Programming Language

- Python

Libraries

- pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- SciPy  
- Scikit-learn  

Environment

- Jupyter Notebook

---

## Methodology

The project follows the Knowledge Discovery in Databases (KDD) framework.

1. Selection  
Relevant tourism datasets were selected from the CSO database.

2. Preprocessing  
Data cleaning and restructuring, including:
- Splitting year and month variables
- Filtering by transport mode and direction
- Removing unnecessary attributes

3. Transformation  
Creation of new dataframes to analyze:
- Total arrivals by year
- Arrivals by transport mode
- Monthly travel trends

4. Data Mining  
Application of exploratory data analysis, statistical modeling, and machine learning algorithms.

5. Interpretation and Evaluation  
Extraction of insights and evaluation of model performance.

---

## Exploratory Data Analysis

Exploratory data analysis techniques included:

- Dataset inspection and summary statistics
- Time series analysis
- Boxplots for outlier detection
- Distribution analysis
- Trend visualization

Visualization libraries used:

- Matplotlib
- Seaborn

---

## Statistical Analysis

Several statistical measures were calculated to understand the distribution of arrivals:

- Mean
- Median
- Range
- Variance
- Standard deviation
- Quartiles and interquartile range
- Skewness
- Kurtosis

The distribution of air arrivals shows moderate variability with slight positive skewness.

---

## Probability Models

Different statistical models were explored as part of the analysis.

Central Limit Theorem  
Used to demonstrate how the sampling distribution of the mean approaches a normal distribution as sample size increases.

Binomial Distribution  
Used to estimate the probability of selecting sea travelers within a random sample.

Poisson Distribution  
Used to model the probability of arrival events occurring within a specific time interval.

These models illustrate how probability theory can support estimation and prediction in travel data.

---

## Machine Learning Models

Two machine learning algorithms were applied to classify travel patterns.

Random Forest

- Train/Test split: 70% / 30%
- Accuracy: approximately 93%

Feature importance analysis indicates that passenger volume is the most relevant variable for classification.

K-Nearest Neighbors (KNN)

Different values of neighbors and test sizes were evaluated.

Best performance:

- Accuracy: approximately 95.6%

---

## Impact of COVID-19

The dataset clearly shows the impact of the COVID-19 pandemic:

- A significant drop in arrivals during 2020 and 2021
- Gradual recovery beginning in 2022
- Increasing travel demand in the post-pandemic period

Removing pandemic years improved model stability and prediction accuracy.

---

## Key Insights

- Air travel represents more than 94% of international arrivals to Ireland.
- Sea travel remains relatively stable across years.
- The COVID-19 pandemic caused a major disruption in international travel.
- Travel demand shows recovery trends after 2022.
- Machine learning models effectively classify travel patterns based on passenger volume.

---

## Conclusion

This project demonstrates how data analytics, statistical modeling, and machine learning techniques can be applied to real-world tourism datasets.

The analysis highlights the disruption caused by the COVID-19 pandemic and the subsequent recovery in international travel to Ireland.

By combining exploratory analysis, statistical methods, probability models, and predictive algorithms, the project provides insights into travel trends and the factors affecting international mobility.

