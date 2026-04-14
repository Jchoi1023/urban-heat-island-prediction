# Urban Heat Island (UHI) Classification — EY AI Data Challenge 2026

Geospatial machine learning project predicting Urban Heat Island intensity across Freetown, Sierra Leone using satellite imagery, building footprint data, and elevation features.

> **Final F1-Score: 0.89** (Baseline: 0.52 → Benchmark: 0.40)

---

## Executive Summary

| | |
|---|---|
| **Challenge** | EY AI Data Challenge 2026 — Urban Heat Island Classification |
| **Goal** | Predict UHI intensity (Low / Medium / High) for 14,105 locations in Freetown, Sierra Leone |
| **Approach** | XGBoost classifier trained on satellite imagery, building footprints, and elevation data |
| **Result** | Weighted F1-score **0.89** (vs. baseline 0.52, benchmark 0.40) |
| **Key Insight** | Model trained on South America generalizes to West Africa — physical drivers of heat transcend geography |
| **Tools** | Python, XGBoost, GeoPandas, exactextract, Tableau |

---

## Project Overview

### Why This Matters

Urban Heat Islands (UHI) are urban areas significantly warmer than surrounding regions — local temperature differences can exceed 10°C due to dense building layouts trapping heat, impervious surface absorption, and waste heat from industry and transportation.

Extreme heat is the **#1 weather-related cause of death** globally. By 2050, 70% of the world's population will live in urban areas where UHIs are a growing concern. The most vulnerable populations — young children, older adults, outdoor workers, and low-income communities — are disproportionately affected.

### The Problem with Traditional Measurement

Current UHI measurement relies on ground traverses: vehicles and bikes physically driving routes to record temperatures. This approach is expensive, geographically limited, and impossible to scale to every at-risk city — particularly in the developing world where data is scarce.

### What This Project Does

This project was developed as part of the **EY AI Data Challenge 2026**, hosted in partnership with UT Dallas. The goal was to build a machine learning classification model that predicts UHI intensity — **Low, Medium, or High** — using freely available satellite imagery and building footprint data, eliminating the need for costly ground-based measurement.

Critically, the model was trained on data from Santiago, Chile and Rio de Janeiro, Brazil, then applied to **Freetown, Sierra Leone** — an entirely different continent — to demonstrate that UHI prediction can generalize across geographies and scale to data-scarce cities worldwide.

---

## Feature Engineering

The key driver of improvement was multi-scale spatial feature engineering across three data sources:

| Feature | Source | Description |
|---|---|---|
| `mean_NDVI` | Sentinel-2 | Vegetation index — 500m buffer mean |
| `mean_NDBI` | Sentinel-2 | Built-up index — 500m buffer mean |
| `mean_NDWI` | Sentinel-2 | Water index — 500m buffer mean |
| `building_density_500m` | Building Footprints | Building count per m² within 500m |
| `building_density_1km` | Building Footprints | Building count per m² within 1km |
| `elevation_m` | OpenTopography (SRTM) | Altitude above sea level |
| `Heat_Vulnerability_Index` | Derived | `building_density / NDVI` ratio |

**Extraction method:** [`exactextract`](https://github.com/isciences/exactextract) for area-weighted raster sampling within spatial buffers (vs. nearest-pixel in baseline).

---

## Model

| | Baseline | Final |
|---|---|---|
| Model | Random Forest | XGBoost |
| Feature Scale | Single-point (100m) | Multi-scale (500m + 1km) |
| Additional Features | None | Elevation + Heat Vulnerability Index |
| Weighted F1-Score | 0.52 | **0.89** |

**Key changes from baseline to final:**
- Replaced `RandomForestClassifier` with `XGBClassifier` (300 estimators, max_depth=6, learning_rate=0.05)
- Replaced nearest-pixel extraction with `exactextract` 500m buffer mean
- Expanded building density to multi-scale (500m + 1km)
- Added elevation data via OpenTopography API
- Engineered Heat Vulnerability Index as a derived feature

---

## Results — Freetown, Sierra Leone

Predictions for 14,105 locations across Freetown:

| UHI Class | Count | % |
|---|---|---|
| High | 6,825 | 48% |
| Medium | 4,233 | 30% |
| Low | 3,047 | 22% |

---

## Key Findings

**1. Freetown is a high-risk city overall**

Nearly half of all measured locations (48%) were classified as High UHI intensity. This is not evenly distributed — risk clusters strongly around outer road corridors and coastal lowland areas, suggesting that urban expansion along these routes is driving heat accumulation.

**2. Elevation is the strongest predictor of heat intensity**

The model identified elevation as the most important feature. Lower-lying areas — particularly the coastal zones near central Freetown and Hamilton in the south — consistently showed High UHI classification, while inland highland areas such as Gloucester and Regent showed predominantly Low to Medium intensity. This aligns with the physical logic that elevated terrain benefits from airflow and reduced impervious surface density.

**3. Building density amplifies heat risk at the neighborhood scale**

Multi-scale building density (500m and 1km buffers) was the second most influential feature group. Areas with high building counts and low vegetation cover — captured by the derived Heat Vulnerability Index (building density / NDVI) — were strongly associated with High UHI classification.

**4. A model trained on South America can predict heat risk in West Africa**

The model was trained exclusively on data from Santiago, Chile and Rio de Janeiro, Brazil, then applied to Freetown, Sierra Leone — an entirely different continent and climate context. Achieving a weighted F1-score of 0.89 on this unseen region suggests that the physical drivers of urban heat (density, vegetation, elevation) generalize across geographies, which has meaningful implications for scaling UHI prediction to data-scarce cities globally.

**Practical implication:**
Urban planners in Freetown could prioritize green infrastructure (street trees, green roofs) and building material upgrades in the identified High-risk corridors — particularly along the northern and eastern outer roads — to reduce heat exposure for vulnerable populations.

![UHI Risk Map — Freetown, Sierra Leone](heatmap.png)
*Predicted UHI intensity across 14,105 locations in Freetown, Sierra Leone. Red = High, Orange = Medium, Green = Low.*

---

## Performance Optimization

The original baseline approach required **3–4 hours** to run due to two bottlenecks. Both were resolved in the final pipeline.

**1. Satellite Feature Extraction: Python loop → `exactextract` (C++ engine)**

| | Original | Optimized |
|---|---|---|
| Method | Per-point nearest-pixel lookup in Python loop | Area-weighted mean extraction via `exactextract` |
| Engine | Pure Python | C++ backend |

The original code iterated over every coordinate individually using `data.sel(method="nearest")`, which was slow for 50,000+ points. The updated approach uses `exactextract`, a C++-based library that computes area-weighted statistics across all points simultaneously — eliminating the loop entirely.

**2. Building Density Calculation: `for` loop → vectorized spatial join**

| | Original | Optimized |
|---|---|---|
| Method | Loop over each point, query buildings individually | Create all buffers at once, then `gpd.sjoin()` |
| Complexity | O(n) sequential queries | Single vectorized spatial join |

The original function looped through every point to count nearby buildings one by one. The optimized version creates all 500m buffers simultaneously and uses `gpd.sjoin()` to match buildings to buffers in a single operation — reducing what was a multi-hour process to minutes.

---



## Tech Stack

- **Python** — pandas, numpy, geopandas, rasterio, rioxarray, shapely
- **Machine Learning** — scikit-learn, XGBoost
- **Geospatial** — exactextract, pyproj, Sentinel-2 GeoTIFF, SRTM DEM
- **Visualization** — matplotlib, seaborn, Tableau

---

## Lessons Learned

**Geospatial Analysis**
- How to extract spectral indices from satellite GeoTIFF files using rasterio and rioxarray
- Coordinate system (CRS) transformations — why EPSG:4326 (lat/lon) must be converted to EPSG:3857 (meters) before buffering or distance calculations
- How to implement spatial buffers and spatial joins to capture neighborhood-level context around each data point

**Machine Learning in Practice**
- The same features with a better model can dramatically change results — switching from Random Forest to XGBoost improved F1 from 0.52 to 0.89 with no additional data
- How to interpret feature importance scores to understand which variables actually drive predictions
- Why latitude and longitude should NOT be used as model features — they cause spatial autocorrelation and prevent generalization to new regions

**Data Engineering**
- Why Python loops fail at scale, and how vectorized operations (spatial joins, batch extraction) solve the problem
- How to use C++-backed libraries (`exactextract`) to eliminate processing bottlenecks on large geospatial datasets
- How to supplement incomplete datasets with external APIs (OpenTopography SRTM) to engineer new features

**Conceptual Insight**
- Single-pixel extraction is noisy — capturing the spatial average within a buffer (500m, 1km) better reflects real-world conditions and improves model stability
- A model trained on one continent can generalize to another if it learns physical drivers (density, vegetation, elevation) rather than location-specific patterns
- Derived features (Heat Vulnerability Index = building density / NDVI) can outperform raw features by encoding domain knowledge directly into the model

---

## Data Sources

- **Sentinel-2 Satellite Imagery** — [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/)
- **Building Footprint Data** — [3D-GloBFP (ESSD Journal)](https://essd.copernicus.org/)
- **Elevation Data** — [OpenTopography SRTM GL1](https://opentopography.org/)
- **Ground Truth UHI Labels** — CAPA Strategies traverse data (EY Challenge)

---

## 👤 Author

**Jihye Choi, Nihal Sharma, Ameya Phansalkar, Taejasvi Mulakala  * | MS Business Analytics & Artificial Intelligence, UT Dallas  
EY AI Data Challenge 2026 — Group 11
