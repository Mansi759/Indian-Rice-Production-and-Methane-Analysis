# Indian Rice Production and Methane Analysis

## 1. Project Overview

This project presents an analytical study of rice production, historical agricultural methane emissions, and rice water-management regimes across India.

The objective is to examine agricultural production patterns, understand historical methane emission trends, compare methane emission factors across different water regimes, and identify states and districts that may warrant further investigation for agricultural carbon project development.

The project integrates rice production data with historical methane emission datasets to develop a preliminary regional assessment.

## 2. Project Objectives

- Analyze historical rice production, cultivated area, and yield across Indian states and districts.
- Examine historical methane emissions from rice cultivation.
- Compare methane emission factors across different rice water-management regimes.
- Understand the distribution of rice water-management regimes across Indian states.
- Integrate agricultural production and methane emission datasets.
- Identify states and districts for preliminary opportunity screening.
- Document data quality, analytical methods, findings, and limitations.

## 3. Data Sources

### Part A – Rice Production Data

**Source Organization:** Directorate of Economics and Statistics (DES), Department of Agriculture and Farmers Welfare, Government of India.

**Dataset:** Area, Production and Yield (APY) of Rice.

**Source Portal:** APY Query Report.

**Coverage:** Agricultural years 1997–98 to 2022–23.

**Geographic Level:** State and district.

**Variables Used:**
- State
- District
- Year
- Area
- Production
- Yield

### Part B – Methane Emissions and Water-Regime Data

**Research Source:** Global Biogeochemical Cycles (2024).

**Research Paper:** *Setting Up Methane Mitigation Measures for Indian Rice Fields: Representative Emissions and New Interpretations.*

**DOI:** 10.1029/2024GB008107

**Supporting Datasets Used:**

- **S4 – Emission Factors:** District-level methane emission-factor estimates across five rice water-management regimes.
- **S5 – Historical Methane Emissions:** District-level historical methane emissions covering 1966–2017.
- **S9 – Water-Regime Distribution:** State-wise rice-area distribution across different water-management regimes, representing 1994.

## 4. Tools and Technologies

- Microsoft Excel
- Power Query
- PivotTables
- Data Cleaning and Data Quality Assessment
- Descriptive Statistics
- Trend Analysis
- Comparative Analysis
- Data Integration
- Agricultural and Environmental Data Analysis

## 5. Project Methodology

The project was conducted through the following analytical stages:

1. Data Understanding
2. Data Quality Assessment
3. Data Preparation and Transformation
4. Descriptive Statistical Analysis
5. Trend and Comparative Analysis
6. State-Level and District-Level Analysis
7. Integration of Part A and Part B
8. Preliminary Opportunity Screening
9. Documentation of Findings and Limitations

Separate process and analysis documentation was prepared for Part A and Part B.

## 6. Part A – Rice Production Analysis

Part A examines historical rice production patterns across Indian states and districts.

**Analysis Areas:**

- Dataset structure and data understanding.
- Missing values, duplicate records, zero values, and unusual observations.
- State-wise cumulative rice production.
- District-wise cumulative rice production.
- State-wise cultivated area and weighted average yield.
- Annual rice production trends.
- Annual cultivated-area trends.
- Production growth compared with area and yield growth.
- District-level production contribution and concentration.
- Preliminary regional prioritization.

**Key Findings:**

- West Bengal recorded the highest cumulative rice production among the analyzed states.
- Uttar Pradesh recorded the highest rice production in 2022–23 among the five selected states.
- Punjab recorded the highest weighted average yield among the five selected states.
- Odisha showed the highest production growth among the five selected states over the analyzed comparison period.
- Rice production increased substantially between 1997–98 and 2022–23.

## 7. Part B – Methane Emissions and Water-Regime Analysis

Part B examines historical agricultural methane emissions and rice water-management regimes.

**Analysis Areas:**

- District-level methane emission-factor comparison.
- Historical methane emission trends from 1966–2017.
- Methane emission contribution by water-management regime.
- State-wise rice water-regime distribution.
- Comparative assessment of emission factors, historical emissions, and rice-area shares.
- District-level cumulative historical methane emissions.

**Five Water Regimes Analyzed:**

1. IR-CF – Irrigated Continuous Flooding
2. IR-IF-MA – Irrigated Intermittent Flooding with Multiple Aeration
3. IR-IF-SA – Irrigated Intermittent Flooding with Single Aeration
4. RF-DP – Rainfed Drought-Prone
5. RF-FP-DW – Rainfed Frequently Flooded with Drainage Water Management

**Key Findings:**

- IR-CF recorded the highest average methane emission factor at 204.55 kg CH4/ha.
- IR-IF-MA recorded the lowest average methane emission factor at 32.39 kg CH4/ha.
- IR-CF contributed approximately 29.02% of cumulative historical methane emissions.
- RF-FP-DW contributed approximately 26.87% of cumulative historical methane emissions.
- IR-IF-SA recorded the highest average rice-area share among the five analyzed regimes.
- West Bengal accounted for five of the ten highest-emitting districts in the historical district-level comparison.

## 8. Combined Analysis

The combined analysis integrates rice production data from Part A with historical methane emission data from Part B.

The objective is to examine regional patterns across agricultural production and historical methane emissions and identify locations that may warrant further investigation.

**Analysis Areas:**

- State-level rice production and historical methane emission comparison.
- District-level rice production and historical methane emission comparison.
- Water-regime emission-factor and historical emission assessment.
- State-level preliminary opportunity screening.
- District-level preliminary opportunity screening.

**Key Findings:**

- West Bengal recorded the highest cumulative rice production among the five selected states.
- Uttar Pradesh recorded the highest historical methane emissions among the five selected states in the 1997–2017 comparison period.
- Purba Bardhaman and Medinipur West were prominent in both rice production and historical methane emissions among the ten selected districts.
- IR-CF and RF-FP-DW showed comparatively high average emission factors and historical emission contributions.
- The combined assessment identified selected states, districts, and water regimes for further investigation.

**Preliminary Regional Screening:**

- **States:** West Bengal and Uttar Pradesh emerged as high-priority regions for further investigation.
- **Districts:** Purba Bardhaman and Medinipur West emerged as prominent preliminary screening candidates.

These classifications are qualitative screening outcomes based on the selected indicators and do not establish actual methane mitigation or carbon-credit feasibility.

## 9. Repository Structure

```text
Indian-Rice-Production-and-Methane-Analysis/
│
├── README.md
│
├── Carbon PartA.xlsx
├── Carbon PartB.xlsx
├── Carbon Final Analysis.xlsx
│
├── Part_A_Process_Phase.docx
├── Part_A_Analysis_Phase.docx
├── Part_B_Process_Phase.docx
└── Part_B_Analysis_Phase.docx
```

## 10. Data Limitations

- The datasets have different time periods and reporting levels.
- Rice production data covers agricultural years 1997–98 to 2022–23, whereas historical methane emissions cover calendar years 1966–2017.
- The combined state and district comparisons use the overlapping methane emission period of 1997–2017.
- Water-regime distribution data represents 1994 and may not reflect current agricultural practices.
- Historical methane emissions should not be interpreted as current emission levels.
- Emission factors and cumulative historical emissions are different indicators and should not be directly compared as equivalent measurements.
- District names and administrative boundaries may differ across source datasets.
- Field-level water-management information, farmer participation, and current agricultural practices were not assessed.
- The analysis does not quantify verified methane reductions or establish carbon-credit eligibility.

## 11. Conclusion

This project demonstrates how agricultural production and environmental datasets can be processed, analyzed, and integrated to support preliminary regional assessment in the agricultural carbon sector.

By examining rice production, historical methane emissions, and water-management regimes, the project identifies selected states, districts, and water regimes that may warrant further investigation.

The analysis provides a data-driven foundation for further research into agricultural methane mitigation opportunities. Field validation, current agricultural practice assessment, and detailed project-level evaluation would be necessary before establishing actual methane mitigation potential or carbon-credit feasibility.

---

**Project Type:** Independent Data Analysis Project  
**Geographic Focus:** India  
**Domain:** Agriculture, Methane Emissions, and Carbon Project Research  
**Tools:** Microsoft Excel, Power Query, PivotTables
