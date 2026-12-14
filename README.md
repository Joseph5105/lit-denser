# Lit Denser
# Team Members
| Member Name | Role | Branch Name |
| ------------------------ | ------------------------- | ----------- |
| Sivagunalan Thamilarasan | Data Engineer | ST/(task) |
| Nathan Gong | Data Engineer | NG/(task) |
| Joseph Lacap | Cloud Engineer | JL/(task) |
| Jin Ha Park | Data Analytics | JH/(task) |
| Erin Yang | Data Visualizer & Metrics | EY/(task) |

# Problem Statements
Wildfires can create a mix of environmental and health challenges across the U.S. - smoke, poor air quality, evacuations, and damaged homes - they can place multiple burdens on nearby locations. Our goal is to combine four datasets on wildfires, air quality, population, and weather to show how wildfires and air quality vary across places with different population densities. 

To do this, we split the U.S. into 10x10(km) grid cells and add weather data so we can compare places with similar conditions. We investigate whether wildfires happen more often in high density areas, whether fires in low density areas burn more acres, and how long air quality takes to return normally after a fire occurs. The 2020 wildfire season was one of the most severe on record, and California is one of the most impacted states in the U.S. for wildfire, so we expect this data to help us see how wildfire damage relates to the community.  

1. Is a 10x10 km grid cell's population density correlated with its average max CO concentration (join, groupByKey, reduce)
2. Is the occurrence of wildfires correlated to the population density of each grid cell? (join, filter, reduce)
3. How long does it take for the local air quality to return to baseline levels after a recent wildfire across high and low population density grid cells? (join, filter, aggregate)
4. Which grid cells with a high population density experience the highest number of days with unhealthy amounts of CO concentration correlated with wildfires? (join, groupByKey, orderBy)
5. Does the frequency of wildfires happen to be higher or lower across places with different densities?
6. Do fires in low density areas burn more acres compared to high density areas assuming the weather/environmental conditions are similar?
7. Does human vs nature caused wildfires change with population density?

# Data Sources with URL, Description, and Schema
## Dataset # 1 - Population Density
- Title: United States Population Density 2020 UN Adjusted (1km resolution)
- Source URL: https://hub.worldpop.org/geodata/summary?id=44771
- Size on disk (uncompressed): 857.5 MB
- Number of records: 15.8 Million Rows
- Method: File

### Schema
| **Column Name** | **X** | **Y** | **Z** |
|-----------------|-------|-------|-------|
| ***Detail*** | *Longitude: East-West Position*<br>*Data Type: float* | *Latitude: North-South Position*<br>*Data Type: float* | *Population Density: People per km²*<br>*Data Type: float* |

## Dataset # 2 - Wildfire - 2020 
- Title: Spatial wildfire occurrence data for the United States, 1992-2024 [FPA_FOD_20260615] (7th Edition)
- Source URL: https://www.fs.usda.gov/rds/archive/catalog/RDS-2013-0009.7 
- Size on disk (uncompressed): 973 MB
- Number of records: 2.66 Million Records (filtered result by FIRE_YEAR = 2020 is 74,530 rows)
- Method: Bulk download

### Schema
| **Column Name** | **FOD_ID** | **NWCG_CAUSE_CLASSIFICATION** | **State** |
|-----------------|------------|-------------------------------|-----------|
| ***Detail*** | *ID: Unique ID for each fire*<br>*Data Type: int* | *Cause: Human / Natural*<br>*Data Type: str* | *Data Type: str* |

## Dataset # 3 - EPA Air Quality
- Title: EPA Air Quality - Specifically CO Data - Year 2020
- Source URL: https://www.epa.gov/outdoor-air-quality-data/download-daily-data 
- Size on disk (uncompressed): 5.1 MB
- Number of records: 22,127 Rows
- Method: File Download

### Schema
| **Column Name** | **Daily Max 8-hour CO Concentration** | **PM2.5** | **Daily AQI Value** | **State** |
|-----------------|---------------------------------------|--|---------------------|-----------|
| ***Detail*** | *CO Level: 8-hour average concentration of carbon monoxide*<br>*Data Type: float* |*Fine particulate matter*<br>*Data Type: float*| *Air Quality Index*<br>*Data Type: int* | *Data Type: str* |

## Dataset #4 - Climate Climatology Lab
- Title: gridMET - daily high-spatial resolution (~4-km, 1/24th degree) surface meteorological data covering the contiguous US (1979-yesterday)
- Source URL: https://www.climatologylab.org/gridmet.html
- Size on disk (uncompressed): ~1.19GB
- Number of records: ~296.8 Million Rows
- Method: File

### Schema
| **Column Name** | **Date** | **Latitude, Longitude** | **pr** | **tmmx, tmmn** | **sph** |
|-----------------|----------|-------------------------|--------|----------------|---------|
| ***Detail*** | *Observation Date*<br>*Data Type: date* | *Latitude & Longitude of Grid Cell*<br>*Data Type: float* | *Daily Precipitation (mm)*<br>*Data Type: float* | *Daily Maximum & Minimum Temperature (K)*<br>*Data Type: float* | *Specific Humidity (kg/kg)*<br>*Data Type: float* |

# Repo Structure
```
└── lit-denser/
    ├── .gitignore
    ├── requirements.txt
    ├── README.md
    └── notebooks/
        ├── 01_create_pop_den_and_fire_rdd.ipynb
        ├── 02_create_climate_and_epa_rdd.ipynb
        ├── 03_join_transform_rdd.ipynb
        ├── 04_density_vs_co.ipynb
        ├── 05_fire_occurence_vs_density.ipynb
        ├── 06_fire_size_and_cause_vs_density.ipynb
        ├── 07_aq_recovery_after_fire.ipynb
        └── 08_metrics_rdd.ipynb
```

## Data processing and visualization

Run the notebooks in this order on a non-serverless Databricks cluster. Notebooks 04 and 08 ran on Lit_Denser Cluster 1 and the others on Lit_Denser Cluster 3. All processing uses RDDs, all data is read from gs://lit-denser-data, and the credentials come from the Databricks secret scope lit-scope-2.

| Order | Notebook | What it does |
|---|---|---|
| 01 | 01_create_pop_den_and_fire_rdd | Cleans the population density and wildfire raw files and saves them to cleaned/population and cleaned/fires |
| 02 | 02_create_climate_and_epa_rdd | Cleans gridMET weather and EPA air quality data and saves them to cleaned/gridmet and cleaned/air_quality |
| 03 | 03_join_transform_rdd | Joins the four sources on 10 km grid cells and writes transformed/join_2020_v1/daily and /fires |
| 04 | 04_density_vs_co | Q1 and Q4: population density vs. CO, and unhealthy CO days near fires |
| 05 | 05_fire_occurence_vs_density | Q2 and Q5: wildfire occurrence and frequency by density group |
| 06 | 06_fire_size_and_cause_vs_density | Q6 and Q7: fire size and cause by density group |
| 07 | 07_aq_recovery_after_fire | Q3: days for CO and PM2.5 to return to baseline after large fires |
| 08 | 08_metrics_rdd | Charts and tables of the run times recorded for the efficiency changes (does not read GCS data) |

Run 01 and 02 first, then 03. Notebooks 04 to 07 only need the output of 03 and can run in any order.
