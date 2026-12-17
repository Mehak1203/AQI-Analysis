# Air Quality in Indian Cities, 2015-2020

**Four cities (Delhi, Patna, Lucknow, Gurugram) account for 88% of all "Severe" AQI days, and pollution peaks every November.** Analysis of 23,500+ daily readings across 25 cities, including a data-quality investigation that led me to exclude one city's corrupted records.

![Heatmap](images/heatmap_city_month.png)

## Key Findings
1. **Northern cities are the most polluted:** Delhi (avg AQI 259.5), Patna (240.8), Gurugram (225.1), Lucknow (218.0). Aizawl (34.8) and Shillong (53.8) are the cleanest.
2. **Winter (204.0) and post-Monsoon (191.4) are the worst seasons;** Monsoon is the cleanest (100.3).
3. **November is the peak month** (218.0, up from 163.5 in October), consistent with post-Diwali and crop-residue burning.
4. **PM10 (r = 0.90) and PM2.5 (r = 0.89) correlate most strongly with AQI** on observed readings.
5. **Delhi, Patna, Lucknow and Gurugram account for 88.3% of all "Severe" AQI days.**
6. **Lockdown:** average AQI fell in 17 of 18 cities between April-May 2019 and April-May 2020 (average -28.4%, median -30.2%), consistent with reduced traffic and industrial activity.

## Charts
![Top cities](images/top10_cities.png)
![Monthly trend](images/monthly_aqi.png)
![Severe days](images/severe_days.png)
![Correlation](images/correlation_heatmap.png)
![Lockdown](images/lockdown_change.png)

## Dataset
[Air Quality Data in India (2015-2020)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india) on Kaggle (`city_day.csv`). Download it and place it in a `data/` folder before running the notebook.

## What I did
1. Cleaned the data: converted dates, dropped Xylene (61% missing), and removed rows with missing AQI.
2. Found and excluded corrupted data for Ahmedabad (see Data Quality).
3. Engineered Year, Month and Season features.
4. Analysed AQI by city, season, month and year, and measured pollutant correlations.
5. Compared lockdown-period AQI (Apr-May 2020) with the same months in 2019.
6. Ran robustness checks on imputation, city rankings and the yearly trend.

## Data Quality
Ahmedabad was excluded: 76% of AQI values above 500 came from this city, its AQI often did not match its pollutant readings, and NO and CO were identical in 65.6% of its rows (vs about 0% in every other city), indicating a source data error.

## Robustness Checks
- **Imputation:** filling gaps with city medians was tested and weakened the PM10-AQI correlation (0.77 vs 0.90 observed), so gaps were left unfilled and correlations use observed readings only.
- **City ranking:** Delhi and Patna rank 1st and 2nd across all years and in 2018-2019 alone; the top 6 cities are identical in both periods.
- **Yearly trend:** among the 6 cities reporting every year from 2015 to 2019, AQI fell about 20% (195.9 to 156.7). The all-city drop (about 30%) is partly due to changes in which cities reported data.

## Limitations
- Seasonal explanations are consistent with the data but were not tested for causation.
- 2020 covers only January to July. Weather also differs between years, so the lockdown comparison cannot attribute the change to the lockdown alone.

## How to run
    pip install -r requirements.txt
    jupyter notebook aqi_analysis.ipynb
