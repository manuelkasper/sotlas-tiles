# Activation zones

One gzip-compressed `.geojson.gz` file per SOTA association, named with the association in lowercase (e.g. `w7w.geojson.gz`). `maketiles.sh` builds vector tiles from every `*.geojson.gz` in this directory.

## Source data

* **CT**  
  LiDAR de Portugal continental, MDT-50cm
* **DL, DM**  
  Höhendaten Deutschland DGM1
* **EA**  
  IGN PNOA MDT50cm 0.5m
* **ER**  
  1 arc-second SRTM data
* **ES**  
  Eesti maapinna kõrgusmudel (DTM), 1 m
* **F, FL**  
  IGN RGE ALTI Digital Terrain Model 1m
* **G**  
  Environment Agency LIDAR Composite DTM 1 m WCS data
* **GM**  
  Scottish Remote Sensing Portal DTM catalogue and survey GeoTIFFs, including eligible Scottish National Land LiDAR Programme releases; survey-specific OGL coverage at 1 m or finer
* **GW**  
  Welsh Government 32-bit DTM Cloud Optimized GeoTIFFs
* **HB, HB0**  
  swissALTI3D data from swisstopo (spatial resolution 0.5 m, accuracy ± 0.3 – 3 m (1σ) depending on the region)
* **JA**  
  GSI DEM1A elevation tiles
* **KH0, KH2, KH6, KH8, KLA, KP4, W**  
  U.S. Geological Survey 3D Elevation Program (3DEP)
* **LA**  
  Kartverket Nasjonal detaljert høydemodell (NDH) DTM, native 1 m grid
* **LX**  
  Administration du cadastre et de la topographie (ACT) LiDAR 2024, 0.5 m
* **OE**  
  BEV ALS DTM data (spatial resolution 1 m, accuracy generally ± 0.5 m, may vary in high altitude)
* **OK**  
  5th Generation Digital Relief Model of the Czech Republic, an official high-precision digital geographic dataset managed by the Czech Office for Surveying, Mapping and Cadastre (ČÚZK) created by airborne laser scanning (LIDAR)
* **OM**  
  LiDAR DTM data (spatial resolution 20 m)
* **ON**
  - Service public de Wallonie, MNT 2021-2022, 0.5 m, absolute vertical accuracy about 0.12 m. Licence CC BY 4.0, attribution "Crédits : Service public de Wallonie".
  - Digitaal Vlaanderen, DHMV II DTM 1 m, RMSEz 0.05 m or better. Flemish model licence for free reuse v1.0, attribution "Bron: Digitaal Vlaanderen".
  - Across the borders: ON/ON-006 La Croix Scaille extends into France (IGN LiDAR HD, Licence Ouverte 2.0, "© IGN"), and ON/ON-009 Iverst into Germany (Geobasis NRW DGM1, dl-de/zero-2-0, no attribution required).
* **OZ**  
  Danmarks Højdemodel – Terræn (DHM/Terræn) 0.4m
* **S5**  
  Geodetska uprava Republike Slovenije (GURS) Digitalni model reliefa (DMR1), 1 m
* **SM**  
  Lantmäteriet Markhöjdmodell Nedladdning (dtm-cog) 1m
* **SP**  
  1 m resolution Digital Terrain Model (NMT) from the Head Office of Geodesy and Cartography (GUGiK), derived from LiDAR surveys (EVRF2007 vertical reference)
* **TK**  
  IGN LiDAR HD Digital Terrain Model 0.5m
* **VE, VO, VY2**  
  NRCan HRDEM Mosaic 1 m DTM
* **W7W**  
  Washington State’s Department of Natural Resources public LiDAR portal
* **ZL**  
  Based on LiDAR data (generalised to a 4m x 4m grid) where available, or NZSoSDEM 15m contour-derived DEM grid otherwise.

## Using the data in other applications

You are welcome to use the activation zone polygons from this repository in your application, provided that it is freely available to users (not for commercial use).

Individual (per summit) activation zone polygons are hosted at the following URLs in GeoJSON and GPX formats, backed by a CDN:

https://az.sotl.as/{summitCode}.{gpx|geojson}

The dash (-) in the summit code is replaced by a slash (/), e.g.

https://az.sotl.as/HB/VS/006.geojson
or
https://az.sotl.as/HB/VS/006.gpx

You can load these files directly in your application as long as you follow these rules:

* Load individual summits only (e.g. on a summit details screen); refrain from bulk-loading AZ polygons for an entire region or association at once.
* For native applications, please make sure your User-Agent header allows identification of the application in case of problems.
* Attribution in a suitable place is appreciated.
* Not for commercial use.

If you cannot follow these rules, then please host the data yourself.

## Adding a new association

Please create a `.geojson` file for the new association following the format specified below, gzip it (`gzip -n -9 w7w.geojson`), and submit a pull request or email it to mk@neon1.net. Also specify the source and accuracy of the data (for the info popup dialog that appears when a user clicks the blue "i" button next to the activation zones layer checkbox in the map options). Thanks!

## Required format

Each file must be a **single** JSON document (not NDJSON or concatenated objects) whose root is a `FeatureCollection`. Every feature is the activation zone of one summit:

- Geometry is a `Polygon`
- Vertices are 2D `[longitude, latitude]` with **at most 6 decimal digits**.
- `properties.summitCode` holds the SOTA reference, e.g. `KH8/MI-002`.
- Other properties are allowed if they are not just another copy of that code.

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": { "summitCode": "KH8/MI-002" },
      "geometry": {
        "type": "Polygon",
        "coordinates": [[[-169.453024, -14.2331], [-169.452955, -14.233161], [-169.45289, -14.2331], [-169.453024, -14.2331]]]
      }
    }
  ]
}
```

## Checking a file

```sh
python3 check_geojson.py w7w.geojson.gz
python3 check_geojson.py *.geojson.gz
```

The script prints `OK` or `FAIL` for each file and exits with status 1 if any file is non-compliant.
