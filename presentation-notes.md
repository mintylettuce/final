# Presentation Notes

## Project summary

This project uses 2024 U.S. Census Bureau American Community Survey (ACS) five-year estimates to compare neighborhood-level income, age, population, household, renter-occupied housing, and home-value estimates across Miami-Dade, Broward, and Palm Beach counties. It provides demographic context for insurance-market questions; it does not measure insurance coverage, premiums, risk, or purchasing behavior.

## Page walkthrough

- **Home:** introduces the research scope, reports the number of block groups and overall medians, and uses an interactive Plotly scatterplot to compare median household income with median home value. Hover reveals each block group's estimates and county.
- **Overview:** retains the original county income-distribution story. The density curves show the distribution of block-group median incomes in each county, and dashed lines mark the county medians.
- **Geographic Analysis:** displays local block-group polygons using Leaflet. The layer selector changes between median income, median age, and median home value; labels and popups show individual area estimates.
- **Demographic Analysis:** uses a Plotly scatterplot to compare median age and median household income, colored by county. A sortable DataTables table summarizes county medians and the renter-unit-to-household ratio.
- **Interactive Explorer:** uses Crosstalk `SharedData` so county, income, and age controls filter both a Plotly income/home-value scatterplot and a searchable DataTables table in the browser.
- **About:** gives the author and project links, then describes the source data, coverage, and limitations in two sections. Email is intentionally not displayed at the author's request.

## Data collection and processing

The source is the 2024 ACS 5-year survey, which pools responses collected from 2020 through 2024. The `download.R` script calls `tidycensus::get_acs()` for Florida block groups in Miami-Dade, Broward, and Palm Beach counties. It requests estimate values (`E`) for these ACS variables:

| Project variable | ACS table | Meaning |
| --- | --- | --- |
| `median_household_income` | `B19013_001` | Median household income in dollars |
| `median_age` | `B01002_001` | Median age in years |
| `total_population` | `B01003_001` | Total population estimate |
| `households` | `B11001_001` | Total households estimate |
| `renter_occupied_units` | `B25003_003` | Renter-occupied housing units estimate |
| `median_home_value` | `B25077_001` | Median value of owner-occupied housing units |

Each observation is identified by its Census GEOID and represents a block group, not a person or a sampled household. The script removes block groups missing median household income or median age. The resulting CSV has 3,589 rows. Median home value is missing for 344 of those rows; the other listed estimates are present in this download. The map uses generalized 2024 Census TIGER/Line block-group boundaries retrieved with `tigris`, transformed to longitude/latitude, and saved as GeoJSON. The 3,589 ACS GEOIDs all match a boundary. The 3,943 source boundary features include areas without a row in the cleaned ACS file; those unmatched features are not drawn on the map.

The estimates and GeoJSON are stored locally under `data/`, so the published widgets need no API key or R server. Basemap tiles are requested from CartoDB Positron in the visitor's browser. The ACS API key is needed only to rerun `download.R` and is stored outside the repository in the user's `.Renviron` file.

## Calculations and findings

- Overall median block-group household income is **$80,511**; overall median block-group age is **42.6 years**; overall median home value is **$444,300** among available estimates.
- Median household income by county is **$76,380** in Miami-Dade, **$80,713** in Broward, and **$86,984** in Palm Beach. The highest-to-lowest difference is **$10,604**. The distributions overlap, so the county medians do not describe every neighborhood.
- County median ages are **42.2 years** in Miami-Dade, **41.7** in Broward, and **45.4** in Palm Beach.
- The ratio of summed renter-occupied units to summed households is **47.6%** in Miami-Dade, **36.0%** in Broward, and **29.4%** in Palm Beach. This is a county aggregate ratio, not the median renter share across block groups.
- Pearson's correlation between block-group median age and median household income is **0.06**, a very weak linear association.
- Pearson's correlation between median household income and median home value is **0.70** among the **3,245** block groups with both estimates. The association is positive, not evidence that income causes home values or that either variable predicts insurance behavior.

County medians are calculated by taking the median of each block group's estimate within that county. The density plot gives each block group equal weight. The renter ratio is calculated by dividing the sum of renter-occupied-unit estimates by the sum of household estimates within each county. Correlations use block-group estimates as paired observations and are not population-weighted.

## Reasonable conclusions and limitations

The data support a descriptive conclusion that block-group income distributions differ somewhat across counties while retaining substantial within-county variation. Income and home value are positively associated in the available block-group estimates, whereas median age and income have little linear association. Renter-occupied housing estimates also vary by county.

These are place-level patterns. Inferring an individual's income, age, housing situation, or insurance behavior from a block-group estimate would be an ecological fallacy. ACS estimates have sampling uncertainty, but margins of error were not retained in the CSV; small differences and rankings should therefore be treated cautiously. The 2020–2024 pooled estimates are not annual observations and cannot establish a trend. The dataset contains no insurance enrollment, premium, claim, property-risk, or purchase-preference variables, so it cannot establish market demand or identify an insurance opportunity. Median home value also describes owner-occupied homes and is not a direct measure of rent, affordability, or an individual property's value. Finally, 344 home-value estimates are missing, and simplified map boundaries are intended for comparison rather than parcel-level analysis.

## Questions your professor may ask

1. **What is the main research question?** How do income, age, and housing estimates vary among Census block groups in three South Florida counties, and what context might those patterns provide for later insurance-market research?
2. **What is one row in the dataset?** One Census block group, a small statistical area. It is not one person, household, insurance customer, or property.
3. **What does “2024 ACS 5-year estimate” mean?** It is an estimate based on responses collected across 2020–2024 and released for the 2024 ACS cycle. It is not a measurement from 2024 alone.
4. **Why use a five-year estimate?** Pooling five years provides estimates for small geographies such as block groups, where a one-year survey sample may be too small.
5. **How were the data collected?** The Census Bureau's American Community Survey surveys households and publishes weighted estimates. This project downloads those public aggregate estimates through the Census API using `tidycensus`.
6. **Which income variable did you use?** `B19013_001`, the ACS estimate of median household income for the block group, measured in dollars.
7. **What does median home value measure?** `B25077_001` estimates the median value of owner-occupied housing units. It is not the value of every home or a measure of rent.
8. **Why did you use medians?** Income, age, and home values can be skewed by extreme values. A median is less sensitive to outliers and describes the midpoint of the block-group estimates.
9. **How did you handle missing values?** The download removes rows missing median income or median age. It retains other available estimates; 344 block groups have no median home-value estimate, so they are absent from plots that require home value.
10. **Why are margins of error important?** ACS values are survey estimates, not exact counts. Margins of error describe uncertainty; because they are not in this project CSV, close differences should not be presented as precise rankings.
11. **What does the income-age correlation of 0.06 tell you?** It indicates almost no linear relationship between those two block-group estimates in this dataset. It does not show that age has no relationship of any kind, and it says nothing about individuals.
12. **What does the income-home-value correlation of 0.70 tell you?** Block groups with higher median incomes tend to also have higher median home values in the complete cases. Correlation does not establish cause, and it does not show whether a household can afford housing or insurance.
13. **Why might income and home value move together?** Higher-income communities may have higher housing demand or different housing stock, among other explanations. This dataset cannot test those mechanisms, so they remain hypotheses.
14. **Are county medians weighted by population?** No. Every block group counts once in the county median and density plot. That describes the distribution of areas, not the distribution of residents.
15. **How is the renter ratio calculated?** Sum renter-occupied-unit estimates in a county and divide by the sum of household estimates. It is a county-level ratio, not the median of neighborhood renter percentages.
16. **How does the map join work?** The ACS table and 2024 TIGER/Line boundaries share a Census GEOID. The map joins on that identifier; all 3,589 cleaned ACS rows matched a polygon.
17. **Does this project prove there is an insurance opportunity in a particular county?** No. It describes demographics only. Testing insurance demand would require insurance-specific data such as policy participation, premiums, claims, eligibility, and relevant risk measures.
18. **Why can the site run on GitHub Pages without R?** Quarto renders the widgets into HTML and JavaScript files, and the map geometry is bundled locally. Filters and charts run in the visitor's browser; only the background map tiles come from an external tile service.
19. **Can this analysis show how neighborhoods changed over time?** No. The current download contains one overlapping five-year estimate period. A valid time comparison would require comparable ACS releases and a careful treatment of changing boundaries and estimate uncertainty.
20. **What would you add next?** Insurance-specific outcome data and ACS margins of error would address major gaps. A future study could also test whether the same patterns hold across years and compare neighborhood estimates with housing-risk measures.