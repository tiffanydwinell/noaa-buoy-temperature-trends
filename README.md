### Overview
In this project, I use regression to investigate sea surface temperature trends from 1999-2025.

### Data
The [dataset](https://www.kaggle.com/datasets/samoilovmikhail/ocean-buoys-data-1980-2025) I used comes from the NOAA National Data Buoy Center (NDBC) and provides ocean conditions from 1999 to 2025, collected by autonomous buoys located in several major ocean basins. I worked with the ```all_buoys_monthly_summary.csv``` file, which provides monthly summaries of the buoy data.

### Methodology
I compared linear regression models with progressively more controls for geographic location, seasonality, and buoy-specific effects to investigate how these factors influence warming estimates. To isolate the effect of time on the target variable, I engineered cyclical seasonal features and re-calculated latitude as distance from the equator. I also removed features highly correlated with the target and filled in missing values with the variable's average or the nearest buoy's value, depending on the amount of missing data.

### Findings
Ocean temperatures displayed a statistically significant warming trend of 0.062°C/year, which decreased to 0.049°C/year after accounting for geographic location and seasonal variation. However, the geographic distribution of buoys expanded toward warmer locations over the years. When accounting for individual buoy identities, the estimated warming trend further decreased to 0.038°C/year, a 38% reduction from the original estimate.

<img src="https://raw.githubusercontent.com/tiffanydwinell/noaa-buoy-temperature-trends/main/figures/avg_yearly_water_temps.svg" width="400">
<img src="https://raw.githubusercontent.com/tiffanydwinell/noaa-buoy-temperature-trends/main/figures/changing_buoy_network.svg" width="800">

### Limitations
Buoys were not evenly spread out among the world's oceans; most were located around North America and close to shore. Several major ocean regions were poorly represented or entirely absent, limiting the generalizability of results to global sea surface temperatures.

### Reproducing the Analysis

1. Install the required Python libraries: pandas, numpy, matplotlib, seaborn, scikit-learn, and statsmodels.
2. Open and run the Jupyter notebook sequentially to reproduce the analysis and visualizations.
