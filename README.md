# Economic and Digital Convergence in Türkiye Compared with EU Countries (2003–2024)

## Research Overview

This project presents a descriptive comparative analysis of economic and digital convergence in Türkiye relative to European Union (EU) countries over the period 2003–2024.

Using data from the World Bank's World Development Indicators (WDI), the study examines changes in economic performance, trade, digital connectivity, technological exports, and price stability across three analytical groups.

The objective is to explore areas of convergence and divergence between Türkiye and EU country groups, identify long-term patterns, and highlight key structural differences.

## Research Scope

- **Period:** 2003–2024
- **Countries:** Türkiye and 27 EU member states (28 countries in total)
- **Data source:** World Bank – World Development Indicators (WDI)
- **Approach:** Descriptive and comparative analysis

### Analytical Groups

- **Türkiye:** Türkiye.
- **EU Emerging:** 13 EU countries.
- **EU Developed:** 14 EU countries.

These groups are analytical classifications based on EU accession timing and are not official World Bank classifications.

## Indicators

The analysis covers six indicators:

1. GDP growth (annual %).
2. GDP per capita, PPP (constant 2021 international $).
3. Exports of goods and services (% of GDP).
4. Individuals using the Internet (% of population).
5. High-technology exports (% of manufactured exports).
6. Inflation, consumer prices (annual %).

## Methodology

The study follows a descriptive comparative approach:

- Data preparation and validation.
- Reshaping the original dataset into a long analytical format.
- Calculating annual group averages.
- Comparing selected benchmark years (2003, 2013, and 2024).
- Measuring changes over the study period.
- Exploring correlations between Internet use and GDP per capita.

European group averages are calculated as simple, unweighted averages of country-level observations. The analysis does not establish causal relationships.

## Key Findings

### 1. GDP per Capita

Between 2003 and 2024, GDP per capita (PPP) increased by:

- **Türkiye:** 136.99%
- **EU Emerging:** 79.48%
- **EU Developed:** 22.58%

Türkiye recorded the highest percentage increase among the three analytical groups over this period.

### 2. Economic Growth

Türkiye's annual GDP growth exceeded the EU Emerging group average in 18 out of 22 years and the EU Developed group average in 20 out of 22 years.

### 3. Digital Connectivity

Internet usage increased substantially across all groups between 2003 and 2024:

| Group | 2003 | 2024 |
|---|---:|---:|
| Türkiye | 12.33% | 87.31% |
| EU Emerging | 27.64% | 89.66% |
| EU Developed | 48.50% | 93.90% |

Türkiye narrowed its Internet-use gap with both EU groups considerably.

### 4. High-Technology Exports

Türkiye's high-technology exports as a share of the corresponding EU group averages increased between 2007 and 2024.

In 2024, Türkiye's indicator value reached approximately 28.76% of the EU Emerging average and 28.89% of the EU Developed average.

The comparison period for this indicator begins in 2007 because earlier observations are unavailable in the dataset.

### 5. Inflation

Inflation remained a major point of divergence.

In 2024, Türkiye's annual consumer price inflation was 58.51%, compared with 2.67% for EU Emerging and 2.33% for EU Developed.

### 6. Export Intensity

Exports of goods and services as a percentage of GDP increased across the EU groups, while Türkiye recorded a more moderate change:

| Group | 2003 | 2024 |
|---|---:|---:|
| Türkiye | 23.19% | 27.57% |
| EU Emerging | 47.60% | 71.98% |
| EU Developed | 47.27% | 68.08% |

## Correlation Analysis

An exploratory Pearson correlation analysis for 2011–2024 examined the relationship between group-level Internet use and GDP per capita (PPP):

- EU Developed: 0.948
- EU Emerging: 0.981
- Türkiye: 0.963

These correlations indicate strong positive associations, but they should not be interpreted as evidence of causation. Shared time trends may influence the observed relationships.

## Data Availability and Limitations

- The original dataset contains 168 country-indicator records and 22 annual observations per record.
- High-technology export observations are unavailable for all countries from 2003 to 2006.
- Missing observations were not replaced with zeros or imputed.
- European group averages are unweighted.
- The analysis is descriptive and does not establish causal relationships.
- Findings depend on the availability and definitions of World Bank WDI indicators.

## Repository Contents

| File | Description |
|---|---|
| `turkiye-eu-convergence-2003-2024.ipynb` | Jupyter Notebook containing the data preparation, validation, analysis, and results. |
| `turkiye_eu_wdi_2003_2024.csv` | Original country-level WDI dataset. |
| `indicator_metadata.csv` | Indicator definitions and analytical classifications. |

## Tools

- Python
- Pandas
- NumPy
- Jupyter Notebook
- Kaggle

## Data Source

World Bank – World Development Indicators (WDI)

https://databank.worldbank.org/source/world-development-indicators

## Research Purpose

This project aims to contribute to a clearer understanding of Türkiye's economic and digital development relative to EU countries through transparent data preparation, comparative indicators, and reproducible descriptive analysis.
## Interactive Tableau Dashboard

Explore the interactive visual analysis of economic and digital convergence between Türkiye and EU countries from 2003 to 2024.

[View the Interactive Tableau Public Dashboard](https://public.tableau.com/app/profile/husam.sultan/viz/Turkey-EU-Economic-Digital-Convergence-2003-2024/)
