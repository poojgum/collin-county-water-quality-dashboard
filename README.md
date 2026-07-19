# Collin County Water Quality Dashboard

An interactive Power BI dashboard analyzing water quality monitoring data across Collin County, Texas — built as a data analysis portfolio project.

## Overview

This dashboard tracks key water quality indicators across 38 monitoring sites in Collin County, TX, using publicly available EPA/USGS data. It covers streams, rivers, wells, and points along Lavon Lake — a regional drinking-water supply reservoir — sampled between January 2021 and November 2025.

## Data Source

Data was pulled from the [Water Quality Portal](https://www.waterqualitydata.us/), a joint data service maintained by the EPA, USGS, and the National Water Quality Monitoring Council. The dataset combines:
- **Site metadata** — location, coordinates, and site type
- **Physical/chemical sample results** — submitted by federal, state, and local monitoring agencies

**Scope:** 38 monitoring sites, 5,244 samples, January 2021 – November 2025.

**Parameters tracked:** pH, dissolved oxygen (mg/L and % saturation), specific conductance, water temperature, total dissolved solids, total suspended solids, chloride, sulfate, nitrate, nitrite, and phosphorus.

## Data Preparation

Raw data was cleaned and standardized using **Python (pandas)** and **Power Query** before loading into Power BI

## Dashboard Features

- **KPI cards** — average pH, water temperature, dissolved oxygen, and total dissolved solids at a glance
- **Trend charts** — dissolved oxygen and specific conductance over time (2021–2025), using only the parameters with consistent, full-range data coverage
- **Sample volume by year** — a transparent look at how monitoring frequency changed over the dataset's timespan
- **Site type distribution** — breakdown of monitoring sites by type (stream, river/stream, lake/reservoir)
- **Interactive map** — geographic view of all 38 monitoring sites across the county

## Tools Used

- **Power BI Desktop** — data modeling, DAX measures, visualization
- **Power Query (M)** — data shaping and type management
- **Python (pandas)** — initial data cleaning and unit-consistency fixes
- **DAX** — calculated measures for parameter averages, sample counts, and site counts

*Data source: [Water Quality Portal](https://www.waterqualitydata.us/) (EPA / USGS / National Water Quality Monitoring Council). This project uses publicly available environmental monitoring data for portfolio/demonstration purposes.*
