Vegetation Distribution of Nigeria: A Python GIS Analysis

Python remote-sensing and GIS project that maps vegetation zones and land cover across Nigeria's 36 states and the FCT, with a local case study of Irepodun LGA, Kwara State.

![Vegetation of Nigeria with state names](maps/map_vegetation_state_names.png)

 What this project does
- Downloads and clips ESA WorldCover 2021 land cover to Nigeria's boundary.
- Combines it with WorldClim 2.1 rainfall, temperature and elevation to build a 14-class vegetation map (rainforest, mangrove, Guinea, Sudan, Sahel and derived savanna, montane, grassland, shrubland, cropland and others). Zones come from measured rainfall, not from assigning types to states.
- Calculates area (km2) and percentage for every class and state, and ranks all 36 states and the FCT.
- Tests how much the zone results change when the rainfall cutoffs move by up to 100 mm.
- Produces maps, charts, CSV tables, an interactive Folium map and a written report.

 Main results
- Computed national area: 908,022 km2, about 2% below the official figure of roughly 923,800 km2.
- Tree cover is 48.9% of the land south of 9 degrees N and 3.1% north of it.
- Forest cover is strongly correlated with rainfall (Spearman rho = 0.87, about 0.25 degree grid cells).
- Cropland is the largest class (about 37% of Nigeria). Jigawa, Kano and Katsina have the highest cropland shares (75 to 83%).
- Zone shares are sensitive to the rainfall cutoffs: shifting them by +/-100 mm moved the derived savanna share by 9.8 percentage points and the rainforest/coastal share by 7.3.

![Vegetation versus rainfall and latitude](charts/chart5_vegetation_vs_climate.png)

 Irepodun LGA, Kwara State
- Mapped area: 741 km2.
- Land cover: trees 45.1%, grassland 40.0%, shrubland 8.4%, cropland 4.2%, built-up 2.3%.
- Mapped cropland is low, but five other Kwara LGAs are also below 5%, so this looks like a regional pattern in the data, not something unique to Irepodun.

 Repository contents
- maps/ : PNG maps and the interactive HTML map
- charts/ : bar, pie, state comparison and climate charts
- tables/ : CSV results (state statistics, class areas, sensitivity test, Kwara LGA comparison)
- Nigeria_Vegetation_Report.md : full report with methods, interpretation and limitations
- the Jupyter notebook with the analysis code

 Data sources
- ESA WorldCover 2021 v200 (Zanaga et al., 2022)
- WorldClim 2.1 (Fick and Hijmans, 2017), 1970-2000 averages
- GADM 4.1 administrative boundaries

 Limitations
- Ecological zones are rainfall bands from about 18 km climate data, so they are approximations and not surveyed boundaries.
- The freshwater swamp forest class is a proxy built from rainfall and elevation.
- Land cover was sampled at about 150 m from 10 m data. Cropland is probably under-mapped, because small mixed farms can be classed as grass or tree cover.
- Tree cover includes plantations and tree crops.
- The analysis covers one year (2021), with no change detection and no field validation.

 Tools
Python, GeoPandas, Rasterio, NumPy, Pandas, Matplotlib, Seaborn, Folium, Jupyter.

## License
Code released under the MIT license. The data belongs to its original providers (ESA, WorldClim, GADM) and is subject to their terms.
