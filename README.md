# ERA5 Flash Flood Analysis — Mauritius (30 March 2013)

## Overview

This repository contains a preliminary ERA5-based reconstruction of the
30 March 2013 flash flood event affecting Port Louis, Mauritius.

The work explores how hydrometeorological diagnostics (ERA5 rainfall)
can be aligned with GTFS transport data to support transport resilience
assessment in Mauritius.

## Objectives

- Reconstruct hourly rainfall for the March 2013 event
- Compare Mauritius area-average vs Port Louis grid cell
- Evaluate cumulative rainfall loading
- Provide an initial evidence base for transport resilience analysis

## Data

**Source:** ERA5 hourly total precipitation  
**Provider:** Copernicus Climate Data Store  
**Variable:** total_precipitation (tp)  
**Units:** converted from metres to millimetres  

**Spatial domain:** Mauritius bounding box  
**Temporal window:** 29–31 March 2013  
**Timezone:** Converted from UTC to Mauritius Time (UTC+4)

## Method summary

1. Download ERA5 hourly data from CDS  
2. Convert precipitation from metres to mm  
3. Compute Mauritius area-average rainfall  
4. Extract nearest grid cell to Port Louis  
5. Generate hourly and cumulative rainfall diagnostics  

## Environment setup

Create the conda environment:

```bash
conda env create -f environment.yml
conda activate era5-mauritius
jupyter notebook
