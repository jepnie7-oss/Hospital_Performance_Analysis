# Hospital Performance Analysis

## Project Overview

This project analyses hospital patient records and bed occupancy data to examine patient outcomes, waiting times, length of hospital stay, and bed utilisation across five hospital departments.

The project applies data cleaning, exploratory data analysis, statistical testing, and data visualisation using Python to identify patterns and generate meaningful insights.

**Important:** This project uses synthetic/generated data for educational and portfolio demonstration purposes. The findings do not represent the performance of an actual hospital.

## Project Objectives

- Examine patient distribution across hospital departments.
- Analyse patient outcomes and their relationship with departments.
- Compare patient waiting times across departments.
- Examine differences in length of hospital stay.
- Evaluate daily, monthly, and quarterly bed occupancy.
- Identify occupancy patterns, variations, and potential outliers.
- Develop recommendations based on the analysis.

## Dataset Description

The project uses two datasets:

### 1. Patient Dataset

- 1,000 patient records.
- 10 variables.
- Includes patient ID, department, age, gender, admission and discharge dates, waiting time, length of stay, bed occupancy, and outcome.

### 2. Bed Occupancy Dataset

- 1,900 records.
- 5 hospital departments.
- 380 observation dates.
- 7 variables, including occupied beds, bed capacity, and occupancy rate.

**Total simulated hospital bed capacity:** 205 beds.

## Data Cleaning and Validation

The data preparation process included:

- Checking missing values.
- Identifying duplicate records and patient IDs.
- Validating department categories.
- Checking age and gender constraints used in the synthetic dataset.
- Validating admission and discharge dates.
- Checking bed capacities and occupied bed counts.
- Verifying occupancy calculations.
- Conducting final consistency checks.

The final validation confirmed that both datasets contained no missing values or duplicate records and passed the project's validation checks.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels

## Statistical and Analytical Methods

- Exploratory Data Analysis (EDA)
- Descriptive statistics
- Data cleaning and validation
- Chi-square test of independence
- Kruskal-Wallis test
- Friedman test
- Wilcoxon pairwise comparisons with Holm adjustment
- Kendall's coefficient of concordance
- Spearman correlation
- Interquartile Range (IQR) outlier detection
- Daily, monthly, and quarterly occupancy analysis

## Key Findings

### 1. Patient Outcomes

| Patient Outcome | Number | Percentage |
|---|---:|---:|
| Discharged | 880 | 88.0% |
| Transferred | 93 | 9.3% |
| Deceased | 27 | 2.7% |

The chi-square test found no statistically significant association between hospital department and patient outcome (p = 0.8953).

### 2. Waiting Time Analysis

Mean waiting times varied across departments:

| Department | Mean Waiting Time (Minutes) |
|---|---:|
| Emergency | 63.60 |
| Internal Medicine | 63.29 |
| Maternity | 58.59 |
| Paediatrics | 63.20 |
| Surgery | 69.16 |

The Kruskal-Wallis test found no statistically significant difference in waiting times across departments (p = 0.4563).

### 3. Length of Stay Analysis

| Department | Mean Length of Stay (Days) |
|---|---:|
| Emergency | 8.02 |
| Internal Medicine | 8.32 |
| Maternity | 7.82 |
| Paediatrics | 8.15 |
| Surgery | 7.46 |

The Kruskal-Wallis test found no statistically significant difference in length of stay across departments (p = 0.3857).

### 4. Bed Occupancy Analysis

The weighted overall bed occupancy rate for the full 2025 reporting period was **10.47%**.

Department-level weighted occupancy:

| Department | Occupancy Rate |
|---|---:|
| Emergency | 16.84% |
| Maternity | 10.81% |
| Paediatrics | 9.29% |
| Surgery | 8.25% |
| Internal Medicine | 7.26% |

June 2025 recorded the highest monthly overall occupancy rate at **12.73%**.

### 5. Departmental Occupancy Differences

The Friedman test identified statistically significant differences in monthly occupancy patterns across departments (p = 0.0001).

Kendall's W was 0.4847, indicating moderate concordance.

Emergency recorded the highest average monthly occupancy.

### 6. Daily Occupancy Outliers

The IQR method identified 10 potential daily occupancy outliers during 2025:

- Five unusually low observations in early January.
- Five unusually high observations in June.

These are statistical flags and should not automatically be interpreted as data errors.

## Recommendations

Based on the simulated findings:

1. Review staffing and bed allocation in relation to changing departmental demand.
2. Investigate unusually high or low occupancy observations.
3. Monitor Emergency department utilisation closely.
4. Continue tracking patient waiting times and length of stay.
5. Use weighted occupancy calculations when comparing departments with different bed capacities.
6. Consider emergency preparedness and specialty requirements before making bed-capacity decisions.

## Limitations

- The datasets are synthetic and do not represent actual hospital records.
- Findings are limited to the assumptions used when generating the data.
- January 2026 contains only 15 days of observations and is not comparable to a complete month.
- Statistical findings cannot be generalised to real hospital operations.
- The analysis does not establish causal relationships.

## Conclusion

This project demonstrates the application of Python and statistical techniques in analysing hospital performance data.

It combines patient-level analysis with bed occupancy evaluation to examine patient outcomes, waiting times, length of stay, and resource utilisation.

The project strengthened practical skills in data preparation, statistical analysis, data visualisation, interpretation, and communicating analytical findings.

## Project Files

- **Analysis Notebook:** Available in the main repository.
- **PDF Report:** `reports/Hospital_Performance_Analysis_Project_Report.pdf`
- **Word Report:** `reports/Hospital_Performance_Analysis_Project_Report.docx`

## Author

**Winnie Jepleting**

BSc Applied Statistics with Computing

*Data Analytics Portfolio Project*
