# Urban Encroachment into Agricultural Lands in Jos Metropolis

This repository presents selected maps, data and findings from a research project on urban encroachment into agricultural land in Jos Metropolis, Plateau State, Nigeria.

The project examined historical land-use and land-cover change, the drivers of urban expansion into farmland, its effects on agriculture and food security, and the roles stakeholders can play in protecting agricultural land.

## Study area

Jos Metropolis is in Plateau State, north-central Nigeria.

![Map of Nigeria showing Plateau State](plateau-state-location-map.jpg)

## Objectives

The study set out to:

1. Characterise the demographic and socio-economic composition of residents of Jos Metropolis.
2. Determine the trend in land-use patterns affecting agricultural land.
3. Identify the drivers of land-use change affecting agricultural land.
4. Assess the effects of urban expansion on crop production and food security.
5. Evaluate how stakeholders can help improve food production in the study area.

## Data and methods

The project combined geospatial analysis with survey research:

- Structured questionnaires administered to 225 respondents
- Key-informant interviews, focus-group discussions and field observation
- Multi-date Landsat imagery obtained through USGS EarthExplorer
- Supervised land-use and land-cover classification using the Maximum Likelihood algorithm
- GIS and statistical analysis using ArcGIS, ERDAS Imagine, SPSS and Microsoft Excel

## Land-cover maps

### 1983-1993 (midpoint: 1988)

![Land use and land cover, 1983-1993](lulc-1983-1993-midpoint-1988.jpg)

### 1993-2003 (midpoint: 1998)

![Land use and land cover, 1993-2003](lulc-1993-2003-midpoint-1998.jpg)

### 2003-2013 (midpoint: 2008)

![Land use and land cover, 2003-2013](lulc-2003-2013-midpoint-2008.jpg)

### 2013-2023 (midpoint: 2018)

![Land use and land cover, 2013-2023](lulc-2013-2023-midpoint-2018.jpg)

## Key findings

### Land-cover change

| Year as reported | Agricultural land | Urban/built-up area |
| --- | ---: | ---: |
| 1988 | 476.53 km² (55.86%) | 63.26 km² (7.42%) |
| 1998 | 580.49 km² (68.06%) | 122.42 km² (14.36%) |
| 2008 | 170.92 km² (23.30%) | 285.61 km² (38.94%) |
| 2018 | 78.57 km² (9.21%) | 384.91 km² (45.13%) |

![Land-cover trend](land-cover-trend.png)

The results show a major shift from an agriculturally dominated landscape in 1998 to a much more urbanised landscape by 2018.

### Main drivers of encroachment

Respondents ranked these drivers highest:

1. Urbanisation: weighted mean 4.52
2. Population growth: weighted mean 4.44
3. Industrialisation: weighted mean 4.28
4. Housing demand: weighted mean 4.06
5. Infrastructure development: weighted mean 3.94

### Main effects on agriculture

Respondents ranked these effects highest:

1. Decreased agricultural land: weighted mean 4.28
2. Smaller farm sizes: weighted mean 4.06
3. Increased food costs: weighted mean 3.94
4. Decreased crop yield: weighted mean 3.72
5. Increased unemployment: weighted mean 3.64
6. Reduced food security: weighted mean 3.34

### Stakeholder roles

The highest-ranked stakeholder actions were community engagement, education and awareness, collaboration between farmers and planners, policy advocacy, and sustainable agriculture practices.

## Recommendations

The project recommends that Plateau State should:

- Implement comprehensive land-use planning.
- Enforce zoning regulations that protect designated agricultural areas.
- Promote urban and peri-urban agriculture.
- Strengthen collaboration among government agencies, planners, farmers, NGOs and agricultural institutions.
- Increase community engagement and public awareness on protecting farmland.

## Repository contents

- The JPG files contain the Plateau State location map and four land-cover maps.
- `land-cover-trend.png` is the land-cover trend chart.
- `land-cover-area.csv` contains the land-cover area and percentage data.
- `drivers-of-encroachment.csv` contains the ranked survey results for drivers.
- `effects-on-agriculture.csv` contains the ranked survey results for effects.
- `stakeholder-roles.csv` contains the ranked survey results for stakeholder roles.

## Data notes

The maps use decade ranges with midpoint years of 1988, 1998, 2008 and 2018, and the land-cover table reports those midpoint years. The trend chart in this repository was redrawn from Table 6 so that it matches the CSV data. The 2008 total area in the project table is 733.56 km², compared with 852.83 km² for the other reported years. These date labels and the 2008 total should be checked against the original classification outputs before the data are cited or reused.
