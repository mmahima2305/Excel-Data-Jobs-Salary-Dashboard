# Data Science Salary Dashboard | Microsoft Excel

An interactive Excel dashboard analyzing **32,672 salary-bearing job posting records from 2023** across **10 job roles** and **111 country/region values**. The project explores how reported annual salaries vary by job title, location, and employment type, while identifying the most frequently represented job platforms for a selected profile.

It is designed to help aspiring data professionals compare roles, understand compensation benchmarks, and make more informed job-search decisions.

## Dashboard Preview

![Data Science Salary Dashboard](images/dashboard-overview.png)

## Project Objectives

- Compare median annual salaries across data science, analytics, engineering and related roles.
- Examine how salaries vary by country and employment type.
- Evaluate the volume of job posting records for a selected role, country and schedule.
- Identify the top job platform for a selected combination of filters.
- Present the findings in an interactive, formula-driven Excel dashboard.

## Dataset Overview

The workbook contains a structured Excel table (`jobs`) with 16 columns, including job title, country, location, company, posting date, employment type, platform, annual and hourly salary, and listed skills.

| Metric | Value |
|---|---:|
| Total job posting records | 32,672 |
| Posting period | January–December 2023 |
| Distinct job title categories | 10 |
| Country/region values | 111 |
| Annual salary records | 22,036 (67.4%) |
| Hourly salary records | 10,636 (32.6%) |
| Records associated with the United States | 25,141 (76.9%) |
| Employment types available in dashboard | 5 |

The source data contains both annual and hourly compensation. **Only nonzero annual salary values are used to calculate the dashboard's median salaries**; the job count includes both annual- and hourly-paid records. Dollar amounts below follow the workbook's displayed currency format.

## Tools and Excel Features

- **Microsoft Excel:** data organization, analysis and dashboard development.
- **Excel Tables and structured references:** centralized source data and readable formulas.
- **Data Validation:** interactive dropdowns for job title, country and employment type.
- **Named Ranges:** connect selected filters, calculations and KPI cards.
- **Dynamic array functions:** `UNIQUE`, `SORT` and `FILTER` for dropdown lists and filtered, ranked data.
- **Lookup and analytical formulas:** `XLOOKUP`, `MEDIAN`, `IF`, `COUNT`, `COUNTIFS`, `SEARCH`, `ISNUMBER` and `SUBSTITUTE`.
- **Data Visualization:** horizontal bar charts with dynamic highlighting, a filled geographic map and linked KPI cards.

## Dashboard Features

The dashboard provides three interactive filters:

| Filter | Purpose |
|---|---|
| Job Title | Choose one of 10 roles. |
| Country | Select one of the 111 available country/region values. |
| Type | Select Full-time, Contractor, Part-time, Internship or Temp work. |

Three KPI cards update based on the selected filters:

- **Median Salary:** median reported annual salary for the selected profile.
- **Job Count:** number of matching job posting records, including those with hourly compensation.
- **Top Job Platform:** platform with the greatest number of postings matching the selected role, country and exact schedule label.

The role comparison chart responds to country and employment type; the geographic comparison responds to job title and employment type; and the employment-type chart responds to job title and country. The role and employment-type charts highlight the selected category.

## Key Findings

### 1. Dashboard snapshot: Full-time Data Analyst in the United States

The following KPIs correspond to the workbook's saved filter selection:

| KPI | Result |
|---|---:|
| Median annual salary | **$90,000** |
| Matching records | **6,480** |
| Records with annual salary | 4,219 |
| Records with hourly salary | 2,261 |
| Top job platform | **Indeed** |

Of the 6,480 matching records, approximately **65.1%** have an annual salary available and contribute to the median salary calculation.

### 2. Median salary and posting volume by job role

**Scope:** United States, Full-time filter. Salaries are rounded to the nearest dollar.

| Job role | Median annual salary | Job records | Annual salary records |
|---|---:|---:|---:|
| Senior Data Scientist | $155,000 | 1,437 | 1,235 |
| Senior Data Engineer | $150,000 | 1,223 | 1,024 |
| Machine Learning Engineer | $150,000 | 134 | 123 |
| Data Scientist | $130,000 | 5,638 | 4,473 |
| Data Engineer | $125,595 | 3,651 | 2,798 |
| Software Engineer | $125,000 | 190 | 148 |
| Cloud Engineer | $115,000 | 23 | 16 |
| Senior Data Analyst | $110,000 | 1,127 | 903 |
| Data Analyst | $90,000 | 6,480 | 4,219 |
| Business Analyst | $90,000 | 610 | 419 |

**Insights:**

- Senior Data Scientist has the highest median salary in this view, at **$155,000**.
- The Data Analyst role has the highest posting volume (**6,480 records**), followed by Data Scientist (**5,638**) and Data Engineer (**3,651**).
- The Senior Data Analyst median is **22.2% higher** than the Data Analyst median, indicating a compensation difference between the two role categories.
- Machine Learning Engineer has a high median salary, but far fewer records than the three most commonly represented roles. Salary and posting volume should be considered together.

![Median annual salary by job title](images/salary-by-job-title.png)

### 3. Geographic salary comparison

The geographic map compares annual salary medians for the selected job title and employment type. For full-time Data Analyst roles, 84 country/region values have annual salary observations.

| Selected country | Median annual salary | Annual salary records |
|---|---:|---:|
| India | $100,500 | 92 |
| Germany | $100,500 | 47 |
| Canada | $98,500 | 31 |
| United States | $90,000 | 4,219 |
| United Kingdom | $89,100 | 69 |
| France | $80,850 | 49 |

These values represent the workbook's particular sample, not national salary estimates. The U.S. has considerably more observations than the other countries shown, and the analysis does not adjust for cost of living or establish whether country-level salary values were currency-normalized.

![Geographic comparison of median annual salaries](images/salary-by-country.png)

### 4. Salary comparison by employment type

**Scope:** Data Analyst, United States. Annual salary observations only for the median.

| Employment type | Median annual salary | Annual salary records |
|---|---:|---:|
| Full-time | $90,000 | 4,219 |
| Part-time | $82,500 | 75 |
| Contractor | $81,477 | 138 |
| Temp work | $75,000 | 21 |
| Internship | $65,000 | 14 |

Full-time roles have the highest median annual salary and the largest annual salary sample for this profile. The internship and temporary-work figures are based on small samples, so they should be interpreted cautiously.

![Median annual salary by employment type](images/salary-by-employment-type.png)

### 5. Top job platforms

For Data Analyst postings in the United States with the **exact** employment schedule label `Full-time`, the leading platforms are:

| Job platform | Matching records |
|---|---:|
| Indeed | 1,426 |
| LinkedIn | 913 |
| ZipRecruiter | 630 |
| Ladders | 499 |
| Snagajob | 427 |

Indeed leads this filtered platform comparison, with approximately **24.4%** of the 5,849 exact full-time records. This identifies the most represented platform in the sample, not necessarily the best platform for securing a job.

![Interactive dashboard with Data Scientist selected](images/dashboard-filtered.png)

## Methodology and Workbook Structure

1. **Data:** stores the underlying records in the structured `jobs` table.
2. **Data Validation:** generates unique dropdown options, ranks roles by matching record count and retrieves the selected role's count.
3. **Jobs:** computes median annual salary by role using conditional array formulas; sorts and splits chart data to highlight the selected role.
4. **Country:** calculates median annual salaries by country, filters out unavailable results and supplies the geographic map.
5. **Type:** compares median annual salaries across employment types and highlights the selected type.
6. **Platform:** counts matching postings by platform, sorts counts in descending order and retrieves the top platform.
7. **Salary_Dashboard:** combines interactive filters, three KPI cards and three visualizations; underlying calculation sheets are hidden to keep the interface clean.

Median is used instead of mean to reduce the influence of extreme salary observations.

### Important Analysis Notes

- The dataset represents 2023 postings with salary information, not the entire job market or current salaries.
- The workbook uses substring matching for employment type in salary and job-count calculations, so compound labels such as `Full-time and Part-time` may match multiple filters. The platform calculation uses exact schedule matching. Thus, the platform result and the main job count have different scopes.
- Salary comparisons exclude hourly-paid postings; hourly pay is not converted into annual salaries.
- Country values, posting records and platform names are used as provided in the source data. Counts are records, not necessarily unique vacancies; geographic and platform comparisons are not adjusted for sampling bias.
- Some small salary samples can produce unstable medians. No adjustment for local purchasing power, experience level beyond the recorded job categories, or inflation is performed.

## Conclusion

The dashboard highlights the importance of evaluating compensation alongside the number of available posting records. In the U.S. full-time view, Data Analyst roles have the highest posting volume, while Senior Data Scientist, Senior Data Engineer and Machine Learning Engineer roles report higher median annual salaries.

For job seekers, these findings offer a starting point for exploring career paths and comparing salary expectations. They also demonstrate why location, employment type, sample size and salary availability matter when interpreting job-market data. The project demonstrates practical Excel skills in formula-based data analysis, interactive dashboard development, KPI design and communicating insights.

## How to Use

1. Download and open `1_Salary_Dashboard.xlsx` in the desktop version of Microsoft Excel (Microsoft 365 recommended for dynamic array functions and the map chart).
2. Navigate to the `Salary_Dashboard` worksheet.
3. Choose a **Job Title**, **Country** and **Type** from the dropdowns.
4. Review the updated KPI cards, role salary comparison, geographic map and employment-type chart.

## Repository Structure

Suggested repository layout:

```text
.
├── 1_Salary_Dashboard.xlsx
├── README.md
└── images/
    ├── dashboard-overview.png
    ├── salary-by-job-title.png
    ├── salary-by-country.png
    ├── salary-by-employment-type.png
    └── dashboard-filtered.png
```

## Potential Future Improvements

- Standardize employment-type matching across all KPIs and charts.
- Add annual salary sample size and minimum-sample thresholds to geographic and role comparisons.
- Add distinct vacancy identification and standardize country and platform labels.
- Extend the analysis to trends over time, remote work, skills or salary ranges.

## Acknowledgements and Data Source

Workbook metadata credits **Luke Barousse**. Add the original dataset/tutorial URL and any relevant attribution or license information here before publishing the repository.

<!-- Replace this comment with the original dataset URL, tutorial/course URL (if applicable), and verified license/redistribution terms. -->
