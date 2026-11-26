# Orange County, FL Heat Equity Map

Interactive map and analysis of tree canopy, heat anomaly, income, and poverty across Orange County, Florida census tracts.

Live map: https://YOURUSERNAME.github.io/orlando-heat-equity-map/

## Data
- Tree canopy and heat anomaly: American Forests, Tree Equity Score (block groups, downloaded from treeequityscore.org, Florida file)
- Median household income and poverty: U.S. Census Bureau ACS 5-year estimates (via Census API)

## Method
Block-group values were averaged to census tracts (simple mean). Tracts were split into income quartiles. Compared lowest vs highest quartile (Welch t-test), correlated canopy with heat anomaly (Pearson, Spearman), and fit OLS: heat anomaly ~ canopy + income. Priority score = mean percentile of heat anomaly, low canopy, and poverty; top 10% flagged.

## Limitations
Heat is the Tree Equity Score "temp_diff" anomaly relative to the urban-area average, not absolute surface temperature. Simple tract averages are not area- or population-weighted. Correlational, not causal.

## Run it yourself
Download the Florida file from treeequityscore.org, get a free Census API key, put the key in analysis.py, and run it.

Author: YOUR NAME
