
# STUDENT EARLY STRESS DETECTION

<img width="227" height="164" alt="STRESS IMAGE" src="https://github.com/user-attachments/assets/d529b148-bbbf-4138-9883-f3090416c7da" />

## Data Analytics Project

### 1. Project Overview
The Student Early Stress Detection project investigates stress patterns among students using data analytics techniques. The project focuses on identifying demographic and academic factors associated with student stress.

The analysis applies descriptive statistics, pivot tables, correlation analysis, and regression analysis to generate insights that can support early identification and management of student stress.

### 2. Project Objectives
- Examine the distribution of stress levels among students.
- Compare stress levels across gender groups.
- Investigate stress distribution across different age groups.
- Examine relationships between study load and stress levels.
- Evaluate the relationship between sleep duration and stress.
- Identify factors that may predict student stress.
- Provide recommendations for early stress detection.

### 3. Tools Used
- Microsoft Excel
- Pivot Table Analysis
- Correlation Analysis
- Regression Analysis
- Data Visualization

---

# 4. PIVOT TABLE ANALYSIS

## 4.1 Age Group Against Stress Level

| Age Group | High | Low | Moderate | Total |
|---|---:|---:|---:|---:|
| 15–17 | 12,115 | 7,336 | 10,794 | 30,245 |
| 18–20 | 30,233 | 21,269 | 27,246 | 78,748 |
| 21–23 | 46,685 | 30,750 | 30,454 | 107,889 |
| 24–26 | 21,513 | 12,988 | 19,468 | 53,969 |
| 27–70 | 9,048 | 6,166 | 3,096 | 18,310 |
| **Grand Total** | **119,594** | **78,509** | **91,058** | **289,161** |

### Interpretation
- The 21–23 age group recorded the highest number of students.
- High stress was the most frequently recorded stress category.
- Students aged 21–23 contributed the largest number of high-stress observations.
- The 27–70 age group recorded the lowest number of moderate-stress observations.

## 4.2 Overall Stress Distribution

| Stress Level | Frequency | Percentage |
|---|---:|---:|
| High | 119,594 | 41.36% |
| Low | 78,509 | 27.15% |
| Moderate | 91,058 | 31.49% |
| **Total** | **289,161** | **100%** |

### Interpretation
High stress represents the largest proportion of the dataset, accounting for 41.36%.

This suggests that high stress is a major category requiring attention in the student population represented by the dataset.

## 4.3 Gender Against Average Stress Level

| Gender | Average Stress Score |
|---|---:|
| Female | 1.1741 |
| Male | 1.1643 |

### Interpretation
- Female students recorded an average stress score of 1.1741.
- Male students recorded an average stress score of 1.1643.
- The difference between the averages is 0.0098.
- Female students recorded a slightly higher average stress score.

The difference is descriptive and does not independently establish statistical significance.

---

# 5. CORRELATION ANALYSIS

## 5.1 Study Load and Stress Level

| Variable Relationship | Correlation Coefficient (r) | Relationship |
|---|---:|---|
| Study Load vs Stress Level | 0.01889 | Very weak positive correlation |

### Interpretation
The correlation coefficient of 0.01889 indicates an extremely weak positive relationship between study load and stress level.

This suggests that changes in study load have almost no linear association with stress level in the observed data.

The result does not establish a causal relationship.

## 5.2 Correlation Matrix

| Variable | Study Load | Stress Level |
|---|---:|---:|
| Study Load | 1.00000 | 0.01889 |
| Stress Level | 0.01889 | 1.00000 |

Note: This is the available two-variable correlation matrix. Other variable correlations from the original project have not been supplied in the retrievable results.

---

# 6. REGRESSION ANALYSIS

## 6.1 Sleep Duration and Stress Level

### Regression Results

| Statistical Measure | Result |
|---|---:|
| Independent Variable | Sleep Duration |
| Dependent Variable | Stress Level |
| Regression Coefficient | -0.03342 |
| R-Squared (R²) | 0.0027 |
| P-Value | 5.6908 × 10⁻¹⁷³ |

### Regression Equation

Stress Level = Intercept - 0.03342(Sleep Duration)

The intercept was not available in the recorded output.

### Interpretation
1. The regression coefficient of -0.03342 indicates a negative relationship between sleep duration and stress level.
2. This suggests that an increase in sleep duration is associated with a small decrease in predicted stress level.
3. The R-squared value of 0.0027 indicates that sleep duration explains approximately 0.27% of the variation in stress level.
4. The reported p-value is extremely small, indicating statistical evidence of an association under the fitted regression model.

Although the relationship is statistically significant, its explanatory power is very low.

---

# 7. SUMMARY OF KEY FINDINGS

The overall analysis produced the following findings:

1. High stress was the most prevalent category, accounting for 41.36% of the observations.
2. The 21–23 age group recorded the highest number of observations and high-stress cases.
3. Female students recorded a slightly higher average stress score than male students.
4. Study load had an extremely weak positive correlation with stress level (r = 0.01889).
5. Sleep duration had a negative regression coefficient of -0.03342.
6. Sleep duration explained only 0.27% of the variation in stress level.
7. The regression result indicated statistical significance, despite its low explanatory power.

---

# 8. RECOMMENDATIONS

Based on the findings, the following recommendations are proposed:

- Educational institutions should strengthen student counselling and mental health support.
- Students should be encouraged to maintain healthy sleeping habits.
- Institutions should conduct periodic student stress assessments.
- Special attention should be given to students experiencing high stress.
- Stress management and academic wellness programmes should be introduced.
- Further research should investigate additional factors associated with student stress.

---

# 9. PROJECT LIMITATIONS

- The findings depend on the quality and representativeness of the dataset.
- The gender comparison is descriptive; a statistical significance test is needed to establish whether the difference is significant.
- Correlation does not establish causation.
- The low R-squared value indicates that sleep duration alone explains very little variation in stress.
- Additional regression predictors may be needed to improve explanatory power.

---

# 10. CONCLUSION

The Student Early Stress Detection project demonstrates the application of data analytics in identifying and examining student stress patterns.

Through pivot table analysis, correlation analysis, and regression analysis, the project identified high stress as the most prevalent stress category and highlighted differences in stress averages across gender and age groups.

The findings emphasize the importance of early stress identification, student counselling, healthy sleep practices, and continuous monitoring of student well-being.

The project provides a data-driven foundation for understanding student stress and supporting informed intervention strategies.

---

**Project Title:** Student Early Stress Detection

**Project Category:** Data Analytics

**Analysis Techniques:** Pivot Tables, Correlation Analysis, Regression Analysis

**Dataset Observations:** 289,161

**Primary Goal:** Early identification and analysis of student stress patterns.
