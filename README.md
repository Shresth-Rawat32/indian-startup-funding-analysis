# indian-startup-funding-analysis
Startup Funding Cycles and Capital Concentration in India (2015–2019)

Overview:
This project presents an empirical analysis of funding cycles and capital concentration in the Indian startup ecosystem between 2015 and 2019. Using publicly reported funding data, the study examines funding trends over time , average deal size dynamics, and the distribution of capital across sectors and startups.
The objective is to understand whether startup funding follows cyclical patterns and whether capital becomes increasingly concentrated across sectors and firms over time.

Research Questions:

1. Does startup funding in India exhibit cyclical behavior?

2. Is average funding per deal increasing over time?

3. How concentrated is capital allocation across industry sectors?

4. How concentrated is funding among individual startups?

5. Does sector-level concentration vary across funding cycles?

Dataset:
The analysis uses the Indian Startups Funding (2015–2021) dataset available on Kaggle.
Only the period 2015–2019 is included in the final analysis due to data completeness considerations (missing funding amounts and dates in later years).

Data cleaning steps:

1. Schema normalization across multiple CSV files.

2. Standardization of funding amounts to USD.

3. Handling of non-numeric entries (e.g., "Undisclosed").

4. Conversion of date fields to datetime format.

5. Removal of incomplete records for time-based analysis.

Methodology:

1. The study follows a descriptive empirical approach:

2. Year-wise aggregation of total funding and deal counts.

3. Calculation of average funding per deal.

4. Sector-level funding aggregation and cumulative share computation.

5. Startup-level concentration analysis (Top 5, Top 10, Top 20).

6. Year-wise sector concentration measurement (Top 3 and Top 5 per year).

7. All calculations were performed using Python (pandas library).

Key Findings:

1. Startup funding exhibits non-monotonic cyclical behavior.

2. Average funding per deal increases over time despite declining deal counts.

3. A small number of sectors capture a disproportionate share of total funding.

4. Funding is heavily concentrated among a limited number of startups.

5. Sector concentration intensifies during peak funding years.

Notes:
This study is descriptive in nature and does not attempt to establish causal relationships. The objective is to provide a structured empirical characterization of funding patterns and capital allocation in the Indian startup ecosystem.
