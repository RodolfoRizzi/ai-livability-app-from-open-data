# Trento15: a livability index built from municipal open data

[![ETL](https://img.shields.io/badge/ETL-Python%20%7C%20GeoPandas-3776AB?style=flat-square&logo=python&logoColor=white)](https://geopandas.org/)
[![App](https://img.shields.io/badge/App-Next.js%2016%20%7C%20Leaflet-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![AI](https://img.shields.io/badge/AI-Gemini%203.1%20Flash-4285F4?style=flat-square&logo=googlegemini&logoColor=white)](https://ai.google.dev/)

Struggling to find the perfect neighborhood or where to move in a city?

Trento15 is an AI-powered app that helps you decide the best neighborhood for you based on the **15-minute city index**.

## Quick facts

| | |
|---|---|
| **Context** | Campionato Nazionale AI, run by AI2B with the University of Trento. Panel from DXC Technology, Dedagroup and Dolomiti Energia |
| **Built in** | One 8-hour session |
| **Input** | 37 municipal open-data layers, roughly 390,000 geographic features |
| **Output** | A walkability score for any address, and the 12 official districts ranked worst first |
| **Stack** | Python, GeoPandas, Node, Turf.js, Next.js 16, React 19, Leaflet, Gemini 3.1 Flash |

## Overview

Trento15 is a web app designed on the **15-minute city** model and can provide citizens and
public administration with an overview of the city's livability based on how many services sit
within a fifteen-minute walk: health, mobility, culture, green space, civic services.

The same area can provide different scores based on the citizen (student, adult, families, and so on). This provides the public administration with a tool to understand where to put new services to improve the livability of the city.


<p align="center">
  <img src="assets/district_ranking.jpg" alt="District ranking and scenario simulator over the city map" width="960">
</p>
<p align="center"><em>Districts ranked worst first by mean access score, with a priority list and a
what-if simulator.</em></p>

## Problem

Trento publishes its data. Published data are not the same as usable data: data need to be clean and normalized. 
Across datasets the same concepts were named different ways. 
Also the data need to be processed to be used in an app that can provide an overview of the city's livability.

## Where the AI is used

**Gemini 3.1 Flash**, in two places.

The first is a function-calling agent with three tools: score an address, find the nearest service in a category, filter the map. Each tool is backed by the same tested queries that are used to draw the panel on screen, so the number in the answer and the number in the interface are the same.

The second is triage. Citizens write free-text reports, and Gemini sorts them into category, urgency
and responsible office, with output constrained to JSON. 

## The pipeline

**37 of 38** published datasets in. **8,046 service points** across 7 categories out, plus 40,236 civic
addresses, district polygons and a precomputed distance grid.

- **Format sniffing.** Resources advertised as GeoJSON arrive as ZIP. The downloader reads the first
  two bytes and extracts on `50 4B` (`PK`). Without it, 13 files fail to parse and nothing reports an
  error.
- **Reprojection.** EPSG:25832 to EPSG:4326, idempotent, logging one representative point per file. A
  wrong CRS is never rejected by a mapping library. It just draws in the wrong place, quietly.
- **Schema unification.** Per-dataset extractors normalise to `{id, category, lat, lon, name, address,
  contacts}`, treating `0` as absent rather than as a measured zero.
- **Precomputation.** A 46×46 grid, 2,116 cells, holding nearest distance per category, computed
  offline so the interactive query is a lookup.

## The scoring

Distance to the nearest service in a category becomes a 0–100 subscore through a piecewise-linear
walking-time decay at **80 m/min**:

| Walking time | Distance | Subscore |
|---|---|---|
| ≤ 5 min | ≤ 400 m | 100 |
| 5–15 min | 400–1,200 m | 100 → 30, linear |
| > 15 min | > 1,200 m | 30 → 0 at 2,000 m |

The fifteen-minute mark stays a visible break in the slope instead of being smoothed into a curve. The
seven subscores then combine through a weight vector chosen by profile: family, student, older
resident, newcomer. Each vector sums to 1, so nothing needs rescaling, and the same flat scores
differently depending on who is asking. Seven unit test suites cover the arithmetic. District scores
are the mean of the grid cells falling inside each polygon.

<p align="center">
  <img src="assets/score_breakdown.jpg" alt="Per-category score breakdown for a selected point" width="960">
</p>
<p align="center"><em>A point scoring 71/100, by category, with the distance behind each number.</em></p>

## Results

| | |
|---|---|
| District spread | **32 to 92 out of 100**, central at the top, peripheral and mountain at the bottom |
| Datasets ingested | 37 of 38 published |
| Service points | 8,046 across 7 categories |
| Query cost | A grid lookup|

## Limitations

- **Straight-line distance, not street network.** In a valley city with a river and steep slopes the
  scores run optimistic, and large green areas reduced to their centroid are that error at its worst.
