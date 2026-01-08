# Bike Infrastructure Analysis - Bachelor's Thesis

## Overview

This repository contains the code and data for my bachelor's thesis on the analysis of bike infrastructure in Germany. The project utilizes the MiD17 (Mobilität in Deutschland 2017) dataset to evaluate bike infrastructure quality, perform logistic regression analysis on cycling behavior, and create visualizations and maps.

## Project Structure

- **Bewertungssystem/**: Evaluation system for bike infrastructure indices
  - `EigenerIndex.ipynb`: Custom evaluation index
  - `Index_Krenn.ipynb`: Krenn's index implementation
  - `Index_Winters.ipynb`: Winters' index implementation
  - Data files: Evaluation results and filtered data

- **Grafiken/**: Graphics and visualizations
  - `Grafiken.ipynb`: Notebook for creating plots and charts

- **Logistische Regression/**: Logistic regression analysis
  - `Logistic_Regression.ipynb`: Analysis of factors influencing cycling
  - Processed data files from MiD17 dataset

- **MapPlot/**: Map visualizations
  - `MapPlotFinal.ipynb`: Final map plotting notebook

- **MiD17-Datensatz/**: Data processing for MiD17 dataset
  - `MiD_B3_Data_processing_v3.ipynb`: Data preprocessing and cleaning
  - Original and merged datasets

## Requirements

- Python 3.8+
- Jupyter Notebook
- Required Python packages:
  - pandas
  - numpy
  - scikit-learn
  - matplotlib
  - seaborn
  - biogeme
  - geopandas (for map plotting)
  - folium (for interactive maps)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/bike-infrastructure-analysis.git
   cd bike-infrastructure-analysis
   ```

2. Install required packages:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn biogeme geopandas folium
   ```

3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

## Usage

1. Start with the data processing notebook in `MiD17-Datensatz/`
2. Run the evaluation indices in `Bewertungssystem/`
3. Perform logistic regression analysis in `Logistische Regression/`
4. Create visualizations in `Grafiken/` and `MapPlot/`

Each notebook contains detailed comments and instructions for execution.

## Data Sources

- **MiD17 Dataset**: German Mobility Panel 2017 (Mobilität in Deutschland)
  - Available from: [Bundesministerium für Verkehr und digitale Infrastruktur](https://www.mobilitaet-in-deutschland.de/)
- **Georeferenced Population Data 2021**: From German Federal Statistical Office
- **Elevation Data**: Terrain data for infrastructure analysis

## Methodology

The analysis includes:
- Bike infrastructure quality assessment using multiple indices
- Statistical modeling of cycling behavior factors
- Spatial analysis and mapping of infrastructure
- Data-driven evaluation of bike-friendly policies

## Results

Key findings include evaluation results for different infrastructure indices and predictive models for cycling adoption. Visualizations and maps illustrate the spatial distribution of bike infrastructure quality.

## Contact

For questions or collaboration, please contact [Kevin Drost] at [kevdrost@web.de]