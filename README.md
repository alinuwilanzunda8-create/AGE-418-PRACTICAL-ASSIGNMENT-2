# AGE 418 – Practical Assignment 2: Farm-Level Cropping & Vegetation Dynamics (Mvomero District, 2021–2025)

**Student Name:** NZUNDA, ALINUWILA SAIMON  
**Registration Number:** AGE/D/2023/0052  
**Institution:** Sokoine University of Agriculture (SUA)  
**Department:** Department of Agricultural Engineering (School of Engineering and Technology)  
**Study Area:** Mvomero District, Morogoro Region, Tanzania (Hembeti, Dakawa, and Doma Wards)  
**Submission Date:** 29 December 2026  

---

## 1. Project Overview
This repository contains the spatial boundaries, reproducible Google Earth Engine (GEE) JavaScript workflow, seasonal summary tables, cartographic maps, and technical report analyzing five-year (2021–2025) cropping patterns across six delineated agricultural parcels (`F01–F06`, each ≥ 5.0 acres) in Mvomero District, Morogoro Region.

The analysis integrates multi-sensor Earth Observation datasets across Mvomero's local bimodal rainfall calendar (**Masika**: March–June; **Vuli**: October–January of Y+1, indexed to Year Y):
* **Optical Remote Sensing:** Sentinel-2 Level-2A (`COPERNICUS/S2_SR_HARMONIZED`), cloud-masked using the Scene Classification Layer (`SCL`) and scaled (`× 0.0001`) to compute 8 spectral indices (`NDVI`, `EVI`, `SAVI`, `NDRE`, `NDMI`, `GNDVI`, `MSAVI2`, and `LSWI`).
* **Synthetic Aperture Radar (SAR):** Sentinel-1 C-Band GRD (`COPERNICUS/S1_GRD`, IW mode, Descending pass), converted from dB to linear power ($10^{	ext{dB}/10}$) before computing `VH/VV` cross-polarization ratios.
* **Agro-Meteorology:** CHIRPS Daily Precipitation (`UCSB-CHG/CHIRPS/DAILY`) aggregated per farm and season.

---

## 2. Delineated Farms Inventory (Verified via NBS 2022 PHC)
| Farm ID | District | Ward | Area (m²) | Area (Acres) | Area (Ha) |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **F01** | Mvomero | Dakawa | 25,222.38 | 6.233 | 2.522 |
| **F02** | Mvomero | Dakawa | 65,406.51 | 16.162 | 6.541 |
| **F03** | Mvomero | Hembeti | 21,738.66 | 5.372 | 2.174 |
| **F04** | Mvomero | Hembeti | 20,603.32 | 5.091 | 2.060 |
| **F05** | Mvomero | Doma | 28,045.06 | 6.930 | 2.805 |
| **F06** | Mvomero | Doma | 74,744.50 | 18.470 | 7.474 |

---

## 3. Repository Structure & Contents
* `README.md` – Project documentation, student details, and instructions to reproduce the workflow.
* `AGE418_Practical_Assignment_2_Report.pdf` – Final technical report detailing methodology, seasonal results, maps, limitations, and references.
* `age418_mvomero_analysis.js` – Google Earth Engine script for cloud masking, index calculation, SAR linear conversion, time-series charting, and CSV export.
* `Mvomero_Farm_Season_Summary_2021_2025.csv` – Seasonal summary dataset (`6 farms × 5 years × 2 seasons = 60 records`) containing optical indices, radar backscatter ratios, observation counts, and CHIRPS rainfall totals.
* `Mvomero_farms_final.shp` (`.shx`, `.dbf`, `.prj`) – Verified 2D farm boundary polygons (`EPSG:4326`) joined with NBS 2022 PHC ward boundaries.
* `Map1_Mvomero_StudyArea.png` – Study area map showing Mvomero District ward boundaries and farm locations.
* `Map2_Farm_Delineation.png` – Delineated farm boundary polygons across Hembeti, Dakawa, and Doma wards.
* `ndvi_timeseries_2021_2025.png` – Five-year Sentinel-2 mean NDVI trajectory chart across `F01–F06`.

---

## 4. How to Reproduce the Analysis
1. **Upload Vector Boundaries:** Upload the four components of `Mvomero_farms_final` (`.shp`, `.shx`, `.dbf`, `.prj`) into your Google Earth Engine Assets.
2. **Run GEE Script:** Open `age418_mvomero_analysis.js` in the [Google Earth Engine Code Editor](https://code.earthengine.google.com/), update the `ee.FeatureCollection(...)` asset path on Line 7 if needed, and click **Run**.
3. **Export Outputs:** View the 5-year NDVI time-series chart in the **Console** tab and run the export task in the **Tasks** tab to download `Mvomero_Farm_Season_Summary_2021_2025.csv` to Google Drive.
