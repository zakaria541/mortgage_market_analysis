# U.S. Mortgage Market Analysis

### Big Data Analysis and Visualisation

## Project Overview
This project analyses the 2017 U.S. mortgage market to uncover key trends in housing affordability, debt burdens, and regional disparities. Using a large real estate dataset covering 39,000 geographic locations across the United States, the analysis identifies high-risk borrower segments and regional patterns to support data-driven decision making for financial institutions.

## Dataset
- **File:** `real_estate_db.csv`
- **Size:** 39,000 rows across U.S. geographic locations
- **Key Variables:**

| Category | Variables |
|---|---|
| Monthly Owner Costs | `hc_mortgage_mean`, `hc_mortgage_median`, `hc_mortgage_stdev` |
| Family Income | `family_mean`, `family_median`, `family_stdev` |
| Gross Rent | `rent_mean`, `rent_median`, `rent_stdev` |
| Second Mortgage | `second_mortgage`, `home_equity`, `home_equity_cdf` |
| Debt | `debt`, `debt_cdf` |
| Population | `male_pop`, `female_pop`, `pop` |
| Geography | `lat`, `lng`, `state`, `city` |

## Tools & Technologies
- **Visualisation:** Tableau
- **Dataset:** U.S. Real Estate Database (2017 Mortgage Originations)

## Analysis & Visualisations

### 1. Scatter Chart — Monthly Owner Costs vs Family Income
- Positive relationship confirmed: higher income households allocate more to housing costs
- Regional outliers identified where urban areas show inflated owner costs despite similar income levels

### 2. Scatter Chart — Gross Rent vs Population Distribution
- Higher population density correlates with higher gross rent
- Urban areas such as New York and California show significantly higher rental costs than rural regions
- Outliers suggest local housing policies can moderate rent levels even in dense areas

### 3. Geographic Map — Monthly Owner Costs
- Spatial distribution of mortgage costs across all 52 U.S. states
- West and East Coast urban centres show significantly higher owner costs ($235–$4,462 range)
- Rural Midwest and Southern states show considerably lower housing cost burdens

### 4. Histogram — Gross Rent Distribution
- Most gross rents concentrated in the $800–$1,200 range
- High-cost outliers above $2,000 concentrated in California and New York
- Rural areas remain at the lower end of the distribution

### 5. Box Plot — Debt vs Second Mortgage
- Homeowners with second mortgages show significantly higher debt levels and greater dispersion
- Indicates elevated financial risk for borrowers with secondary loans

### 6. Cluster Analysis — Debt vs Second Mortgage
- K-means clustering identified two distinct borrower segments:
  - **High-risk:** High debt levels with second mortgages
  - **Low-risk:** Low debt with no secondary loans
- Provides actionable basis for targeted financial product development

## Key Findings
- 30% of households spend more than 30% of their income on housing costs
- 16% of renters spend more than 50% of their income on rent, reflecting acute affordability pressures
- Median monthly owner cost of $1,208 masks sharp regional differences between urban and rural areas
- 13.8% of homeowners hold second mortgages or home equity loans, indicating elevated debt risk
- Urban areas on the West and East Coasts consistently show the highest housing costs nationally

## Business Implications
- Flexible loan products (low-down-payment mortgages) needed for middle and low-income households
- Rent-to-own programmes could address affordability gaps in high-density urban markets
- Regional product differentiation — premium financing for urban areas, affordable loans for rural markets
- Debt consolidation programmes targeted at high-risk borrowers with second mortgages

## Files
| File | Description |
|---|---|
| `real_estate_db.csv` | U.S. real estate dataset (39,000 geographic locations) |
| `mortgage_market_analysis.pdf` | Full project report with Tableau visualisations |

## Author
**Zakaria Gou-Ali**
MSc Business Analytics — University of Greenwich
[LinkedIn](https://www.linkedin.com/in/zakaria-gou-ali-896175347/)
