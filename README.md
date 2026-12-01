# Landslide Susceptibility Mapping in Salaman District, Magelang Regency

Spatial multi criteria hazard analysis evaluating landslide susceptibility across Salaman District and the surrounding Menoreh Hills, Central Java, using **QGIS 4.2.3**.

![Landslide Susceptibility Map of Salaman](Maps/Peta_Kerentanan_Tanah_Daerah_Kec.Salaman_Jawa%20Tengah.png)

## Project Overview
Salaman District lies at the transition between the rugged structural terrain of the Menoreh Hills in the southwest and gentler fluvial-volcanic plains in the northeast. This project integrates topographic, geological, hydrological, and vegetation parameters into a **Multi Criteria Decision Analysis (MCDA) – Weighted Overlay** model to classify terrain into five landslide susceptibility zones at an **8.28 m** spatial resolution (`WGS 84 / UTM Zone 49S`, `EPSG:32749`).

## Data Sources & Parameters
All raster datasets were reprojected to `EPSG:32749`, resampled and aligned to the DEMNAS reference grid (`8.28 m` pixel size), and reclassified into standardized susceptibility scores from `1` (Very Low) to `5` (Very High):

| Parameter | Weight | Source & Spatial Resolution | Processing Method |
| :--- | :---: | :--- | :--- |
| **Slope** | 30% | DEMNAS BIG (~8.28 m) | Terrain slope gradient extraction in degrees |
| **Lithology** | 25% | Geological Map of Yogyakarta Sheet (Badan Geologi) | Vector digitization & scoring (Old Andesite / Kebo-Butak Formation, Young Merapi Deposits, Alluvium) |
| **NDVI** | 20% | Sentinel-2 ESA (Bands 4 & 8, 10 m) | Normalized Difference Vegetation Index calculation & bilinear alignment |
| **Rainfall** | 15% | CHIRPS 2.0 (~5.5 km native) | Bilinear resampling to 8.28 m (`238.60 – 332.92 mm`) |
| **Topographic Wetness Index (TWI)** | 10% | DEMNAS BIG (~8.28 m) | Depressionless DEM filling & GRASS `r.topidx` computation |

## GIS Workflow
1. **Preprocessing & CRS Standardization:** Defined the Area of Interest (AOI) boundary and transformed all vector and raster inputs into `EPSG:32749`.
2. **Morphometric & Hydrological Extraction:** Generated slope gradient and TWI layers from depression-filled DEMNAS elevation data.
3. **Geological & Remote Sensing Integration:** Digitized lithological formations with topology cleaning (`Fix geometries` and `Difference`) and computed NDVI from Sentinel-2 red and near-infrared bands.
4. **Grid Alignment & Reclassification:** Resampled CHIRPS precipitation via bilinear interpolation to match the `8.28 m` DEMNAS grid and reclassified all five parameters onto a `1–5` scale.
5. **Weighted Overlay & Cartographic Layout:** Combined weighted rasters in Raster Calculator, categorized final indices into five susceptibility classes (`Sangat Rendah` to `Sangat Tinggi`) draped over a 3D hillshade relief, and produced an A3 300 DPI cartographic layout.

## Key Spatial Findings & Area Distribution
Across the **27,023.65 Ha** study area, ground movement susceptibility is dominated by moderate to low hazard zones in the central and northeastern sectors, while high-risk terrain is concentrated along the steep Menoreh Hills ridges in the southwest:

| Susceptibility Class | Indonesian Label | Area (Ha) | Percentage (%) |
| :--- | :--- | :---: | :---: |
| **Very Low** | Sangat Rendah | 5,337.21 | 19.75% |
| **Low** | Rendah | 8,516.44 | 31.51% |
| **Moderate** | Sedang | 10,511.08 | 38.90% |
| **High** | Tinggi | 2,658.64 | 9.84% |
| **Very High** | Sangat Tinggi | 0.28 | 0.001% |
| **Total** | — | **27,023.65** | **100.00%** |

## Repository Contents
* `maps/Peta_Kerentanan_Tanah_Daerah_Kec.Salaman_Jawa Tengah.png` — Final A3 300 DPI cartographic map layout.
* `data/Zona_Kerentanan_Tanah_Kec.Salaman_Jawa Tengah.geojson` — Simplified susceptibility zone polygons (`EPSG:4326`).
* `data/Batas_AOI.geojson` — Study area boundary polygon (`EPSG:4326`).
* `data/Statistik_Luas_Kerentanan_Tanah.csv` — Area (`Ha`) and percentage distribution per susceptibility class.
* `Qgis_SaveFile/Qgis project_Analisis_Kerentanan_Tanah_Kec.Salaman_Jawatengah.qgz` — QGIS project workspace file.

---
**Author:** Octa Fadilah — Geophysical Engineering (2026)
