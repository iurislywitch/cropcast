# data

Not tracked in git (~15 GB). The notebooks rebuild everything here; the third-party sources keep their own licenses and terms of use.

```
data/
├── raw/        downloads, written by raw_data.ipynb and raw_usa_satellite.ipynb (~5.7 GB)
├── interim/    intermediate tables, written by assemble.ipynb
└── final/      model-ready datasets, written by assemble.ipynb (~8.9 GB)
```

## Sources (`raw/`)

### Yields
| Country | Source | Level | Files |
|---|---|---|---|
| USA | [USDA NASS Quick Stats](https://quickstats.nass.usda.gov/api) (API key needed) | county | `usa/yields_county_<crop>.csv` |
| Brazil | [IBGE SIDRA](https://sidra.ibge.gov.br/) PAM tables 1612 (temporary crops) and 839 (1st / 2nd corn crop) | municipality | `brazil/pam_1612.csv`, `brazil/pam_839_corn_safras.csv` |
| Argentina | [MAGyP Estimaciones Agrícolas](https://datosestimaciones.magyp.gob.ar/) | department | `argentina/estimaciones_raw.csv`, `argentina/yields_argentina.csv` |

Crops: corn, soybean, wheat, cotton and sorghum.

### Farm practices and calendars
| Source | Contents | Files |
|---|---|---|
| NASS Census of Agriculture (2012, 2017, 2022) | tillage, cover crops, irrigated land by county | `usa/census_*.csv` |
| NASS Crop Progress & Condition | weekly % planted / harvested and condition by state | `usa/progress_<crop>.csv`, `usa/condition_<crop>.csv` |
| NASS Agricultural Chemical Use | fertilizer and pesticide applications by state | `usa/chemicals_<crop>.csv` |
| NASS Grain Stocks | quarterly stocks by state | `usa/stocks_<crop>.csv` |
| USDA ERS Adoption of GE Crops | % herbicide-tolerant and Bt seed by state | `usa/ers_ge/` |
| IBGE Censo Agropecuário 2017 (tables 6847, 6851, 6855, 6857) | fertilizer, pesticide, no-till, irrigation by municipality | `brazil/censo2017/` |
| MAPA ZARC *Tábua de risco* | official sowing windows and climate risk by municipality | `brazil/zarc/` |

### Satellite, weather and soil (Google Earth Engine)
Exported to Google Drive, then moved here by hand.

- `ee/<country>_<year>.csv`: monthly means over cropland (ESA WorldCover mask) per region. MODIS NDVI/EVI (MOD13Q1), land surface temperature (MOD11A2) and ET (MOD16A2GF); ERA5-Land temperature, dew point, radiation, soil water, wind, hot/frost days and precipitation; CHIRPS precipitation; SMAP L4 soil moisture (2015 onward).
- `ee/<country>_static.csv`: SoilGrids (0–30 cm), elevation, slope, cropland fraction.
- `ee16/`: USA only, every 16 days over each crop's own fields (USDA Cropland Data Layer masks). MODIS bands (incl. NIRv, LSWI, LAI/FPAR, GPP) plus gridMET weather. `usa_terrain*.csv` holds field terrain (SRTM, CSP ERGo, MERIT Hydro).

### Other
| Source | Files |
|---|---|
| NOAA CPC ENSO indices, ONI and RONI | `global/oni.*`, `global/roni.*` |
| Boundaries: US Census counties, IBGE municipalities/states (via `geobr`), Argentina departments (Georef) | `boundaries/` |
| API response caches | `_cache/` |

## Outputs
- `interim/`: long yield and planted-area tables, ZARC calendar, monthly EE features.
- `final/`: `dataset_<align>[_total]` (all features, one row per country × crop × region × season, for the `area`, `ndvi` and `fixed` calendar alignments), `model_<align>[_total].parquet` (compact model inputs), `feature_sets.json`, `usa16.parquet` (USA 16-day data), and the county and region risk profiles.
