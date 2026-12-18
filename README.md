## Overview
In this project, I analyzed sea surface temperature trends by controlling for confounding variables and analyzing warming rates by region.

## Data
The [dataset](https://www.kaggle.com/datasets/samoilovmikhail/ocean-buoys-data-1980-2025) I used comes from the NOAA National Data Buoy Center (NDBC) and provides ocean conditions from 1999 to 2025, collected by autonomous buoys located in several major ocean basins. I worked with the ```all_buoys_monthly_summary.csv``` file, which provides monthly summaries of the buoy data.

## Methodology
I investigated sea surface temperature trends in 3 stages:
1. First, I identified the strongest predictors of sea surface temperature using linear regression.
2. Then, I analyzed warming trends from 1999-2025 while controlling for important features identified in Part 1 and geographic changes in the buoy network.
3. Finally, I applied K-Medoids to identify differences in warming trends across geographic regions from 2010-2025.*

**Narrower time period used in order to maintain a consistent sampling period across clusters.*

### Feature Engineering
To isolate the effect of time on the target variable, I engineered cyclical seasonal features and re-calculated latitude as distance from the equator. I also removed features with a high percentage of missing values and filled in missing values for ```avg_wave_height``` using temporal and spatial proximity.

## Findings
### Regression
Ocean temperatures displayed a warming trend of 0.062°C/year, which decreased to 0.049°C/year after accounting for geographic location and seasonal variation. However, the buoy network had expanded toward warmer locations over the years. After accounting for this factor, the estimated warming trend further decreased to 0.038°C/year, a 38% reduction from the original estimate.

<img src="https://raw.githubusercontent.com/tiffanydwinell/noaa-buoy-temperature-trends/main/figures/changing_buoy_network.svg" width="800">

### K-Medoids
Five of eight geographic clusters displayed statistically significant warming trends (α=0.05). The Caribbean and tropical western Atlantic region had a higher warming rate than California coastal waters, with nonoverlapping 95% confidence intervals.

<img src="https://raw.githubusercontent.com/tiffanydwinell/noaa-buoy-temperature-trends/main/figures/cluster_trends_map.svg" width="600">

## Limitations
Buoys were not evenly spread out among the world's oceans; most were located around North America and close to shore. Several major ocean regions were poorly represented or entirely absent, limiting the generalizability of results to global sea surface temperatures.

## Reproducing the Analysis

This project was developed using Python 3.13.18.
1. Clone or download this repository.
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open and run all cells sequentially in the notebook (use Google Colab or Jupyter Notebook).
