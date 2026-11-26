# UrbanEV: Exploratory Data Analysis of Urban Electric Vehicle Charging Demand

## Project Overview

This project focuses on analyzing urban electric vehicle (EV) charging demand using the UrbanEV dataset. The main objective is to explore temporal and spatial charging patterns, understand regional differences in charging behavior, and investigate the relationship between charging infrastructure and electricity demand.

The analysis examines hourly charging volume across 275 Traffic Analysis Zones (TAZs), providing insights into how EV charging demand varies over time and across geographical regions.

## Research Objectives

- Analyze the temporal patterns of hourly EV charging demand.
- Investigate daily and weekly charging behavior.
- Explore spatial variations in charging demand across different TAZ regions.
- Examine the relationship between charging infrastructure capacity and average charging demand.
- Identify regional differences and potential spatial patterns in EV charging behavior.

## Dataset Description

The analysis uses the UrbanEV dataset, which includes information related to:

- **Volume:** Hourly EV charging volume.
- **Occupancy:** Charging station occupancy information.
- **Duration:** Charging duration data.
- **Adjacency Matrix:** Spatial relationships between regions.
- **Infrastructure Information:** Regional charging infrastructure characteristics.

The dataset contains 4,344 hourly observations across 275 regions.

## Methodology

The project follows an Exploratory Data Analysis (EDA) approach, including:

1. Data loading and preprocessing.
2. Data validation and consistency checks.
3. Charging demand distribution analysis.
4. Temporal demand analysis.
5. Spatial demand analysis.
6. Spatial-temporal pattern visualization.
7. Investigation of charging infrastructure and demand relationships.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Project Structure

- `UrbanEV_EDA.ipynb`: Main notebook containing the analysis, visualizations, and research workflow.
- `data/`: dataset is available from the Dryad repository (https://datadryad.org/dataset/doi:10.5061/dryad.np5hqc04z)  and the processing code released by the dataset
authors is available at( [https://github.com/IntelligentSystemsLab/UrbanEV](https://github.com/IntelligentSystemsLab/UrbanEV)) .
- `Outputs/`: Generated figures and analysis outputs.

## Expected Outcomes

This analysis aims to provide a better understanding of urban EV charging demand, highlight temporal and geographical variations, and support further research into urban charging infrastructure planning.
