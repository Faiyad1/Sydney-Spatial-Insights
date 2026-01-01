# Sydney Spatial Insights

**DATA2001 - Data Science, Big Data and Data Variety**  
The University of Sydney  
28 May 2025

<mark>**Academic Integrity:** The use of AI tools is not permitted for this assignment.</mark>

A geospatial analysis of liveability scores across Sydney SA2 regions using PostgreSQL, PostGIS, and Python.

## Overview

This project analyzes liveability scores for Statistical Area Level 2 (SA2) regions in Sydney using geospatial data, demographic information, and points of interest. The analysis focuses on three SA4 regions:

- Sydney - City and Inner South
- Sydney - Eastern Suburbs
- Sydney - Inner West

## Table of Contents

- [Requirements](#requirements)
- [Setup](#setup)
- [Usage](#usage)
- [Analysis Tasks](#analysis-tasks)
- [Key Findings](#key-findings)
- [Project Structure](#project-structure)

## Requirements

### Software
- Python 3.x
- PostgreSQL with PostGIS extension

### Python Libraries
```
sqlalchemy
pandas
geopandas
geoalchemy2
psycopg2
requests
matplotlib
plotly
```

## Setup

1. Install PostgreSQL and enable the PostGIS extension
2. Install required Python packages
3. Open `Data2001.ipynb` and update the configuration:
   ```python
   path_to_assignment_folder = r"<path_to_Data_folder>"
   password = <your_postgres_password>
   ```

## Usage

Run all cells in `Data2001.ipynb` sequentially. Ensure PostgreSQL is running and the Data folder path is correctly configured.

## Analysis Tasks

### Task 1: Database Setup
Imports all datasets into PostgreSQL with appropriate schemas, primary keys, foreign keys, and spatial indexes.

### Task 2: API Data Collection
Fetches Points of Interest (POI) data from the NSW Maps API for selected SA4 regions.

### Task 3: Liveability Scoring
Calculates four metrics for each SA2 region:

| Metric   | Description                                         |
|----------|-----------------------------------------------------|
| Business | Selected industry businesses per 1,000 people       |
| Stops    | Count of public transport stops                     |
| Schools  | School catchment area per young person (0-19 years) |
| POI      | Count of selected points of interest                |

Metrics are standardized using z-scores and combined via sigmoid transformation to produce a final liveability score (0-1).

### Task 4: Visualization & Analysis
- Interactive choropleth map of liveability scores
- Box plots comparing score distributions across SA4 regions
- Stacked bar charts showing metric contributions
- Correlation analysis between median income and liveability scores

## Key Findings

- Pearson correlation between median income and liveability score: **0.27**
- Top-scoring regions include Five Dock - Abbotsford, Rose Bay - Vaucluse - Watsons Bay, and Sydney (North) - Millers Point

## Project Structure

```
├── Data/
│   ├── Businesses.csv              # Business counts by industry per SA2
│   ├── Income.csv                  # Median income data by SA2
│   ├── Population.csv              # Population demographics by SA2
│   ├── Stops.csv                   # Public transport stop locations
│   ├── Catchments/                 # School catchment shapefiles
│   └── SA2_2021_AUST_SHP_GDA2020/  # Australian SA2 boundary shapefiles
├── Data2001.ipynb                # Main analysis notebook
├── DATA2x01Assignment.pdf          # Assignment specification
└── README.md
```
