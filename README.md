# National Infrastructure Completeness Dashboard

**Country:** Ghana
**CRS:** EPSG:25000 - Leigon / Ghana Metre Grid
**Project files:** `National_Infrastructure_Completeness_Dashboard.qgz`, `Regional_Financial_Service_Density_Ranking.qgz`

---

## Overview

This project produces a regional-level infrastructure completeness scorecard for Ghana, assessing the presence and density of three core infrastructure pillars: health facilities, power generation assets, and airports. Each region is scored on a 1-3 scale based on how many of the three pillars are represented, and a completeness label (Partial, Moderate, Complete) is assigned. A companion financial service density ranking layer is also produced.

---

## Objectives

- Score all 16 administrative regions of Ghana on infrastructure completeness across health, power, and aviation.
- Generate a financial service density ranking by region, normalised by area.
- Produce a summary dashboard with both completeness scores and financial density statistics for planning and investment prioritisation.

## Methodology

**Infrastructure Completeness:**
1. Health facilities, power plants, and airports aggregated by region using spatial joins.
2. Each region checked for the presence of at least one asset in each of the three pillars.
3. Completeness score (1-3) calculated and labelled: Partial (1 of 3), Moderate (2 of 3), Complete (3 of 3).
4. Output stored in `infra_completeness_regions.gpkg` with per-region attribute tables summarised in `infra_completeness_summary.csv`.

**Financial Service Density Ranking:**
1. Financial services counted per region and normalised by region area (sq km) to produce `fs_density` (outlets per sq km).
2. Regions ranked 1-16 by density.
3. Output stored in `financial_service_density_by_region.gpkg` and summarised in `financial_service_density_summary.csv`.

## Infrastructure Completeness Results

| Region | Score | Label | Health Count | Power Assets | Airport |
|--------|-------|-------|-------------|--------------|---------|
| Greater Accra | 3 | Complete | 819 | 5 | Yes |
| Western | 3 | Complete | 109 | 7 | Yes |
| Northern | 3 | Complete | 92 | 1 | Yes |
| Bono | 3 | Complete | 34 | 1 | Yes |
| Ashanti | 2 | Moderate | 155 | 0 | Yes |
| Eastern | 2 | Moderate | 107 | 2 | No |
| Upper East | 2 | Moderate | 39 | 1 | No |
| Upper West | 2 | Moderate | 32 | 0 | Yes |
| Volta | 1 | Partial | 191 | 0 | No |
| Central | 1 | Partial | 142 | 0 | No |
| Oti | 1 | Partial | 55 | 0 | No |
| Western North | 1 | Partial | 40 | 0 | No |
| Ahafo | 1 | Partial | 34 | 0 | No |
| Bono East | 1 | Partial | 27 | 0 | No |
| Savannah | 1 | Partial | 15 | 0 | No |
| Northern East | 1 | Partial | 5 | 0 | No |

## Financial Service Density Ranking (Top 5)

| Rank | Region | Outlets | Area (sq km) | Density (per sq km) |
|------|--------|---------|--------------|---------------------|
| 1 | Greater Accra | 1,279 | 3,699 | 345.74 |
| 2 | Central | 143 | 9,664 | 14.80 |
| 3 | Western | 180 | 14,258 | 12.62 |
| 4 | Volta | 117 | 9,825 | 11.91 |
| 5 | Ashanti | 258 | 24,379 | 10.58 |

National mean density: 26.57 per sq km | Median: 3.28 per sq km

## Output Layers

| File | Description |
|------|-------------|
| `infra_completeness_regions.gpkg` | Regions with completeness score and per-pillar counts |
| `infra_completeness_regions_v2.gpkg` | Revised completeness layer with updated attributes |
| `infra_completeness_summary.csv` | Tabular summary of all regions with full attribute breakdown |
| `financial_service_density_by_region.gpkg` | Regions with financial service density and rank |
| `financial_service_density_summary.csv` | Ranked financial service density table with statistics |

## Deliverables

| File | Type |
|------|------|
| `National_Infrastructure_Completeness_Dashboard.qgz` | QGIS project (dashboard) |
| `Regional_Financial_Service_Density_Ranking.qgz` | QGIS project (density ranking) |
| `National_Infrastructure_Completeness_Dashboard.pdf` | Exported map layout |
| `Financial_Service_Density_Ranking.pdf` | Exported density ranking layout |

## Notes

- No `reference_layout.png` is present in this folder; layout reference is embedded in the PDF exports.
- Greater Accra's financial density (345.74 per sq km) is an extreme outlier driven by its small area and national concentration of banking infrastructure.
- The completeness score is binary per pillar (presence/absence); weighting by asset count or capacity would yield a more granular composite index.
