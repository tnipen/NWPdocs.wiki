Overview
--------

The Nordic post-processed products consists of products that describe the current weather and in the past (analyses) and our best estimate of the weather in the future (forecasts). The products integrate output from MetCoOp Ensemble Prediction System (MEPS) as well as measurements from professional stations, citizen stations, and radar. These products are **deterministic**, that is they contain only a single realization of the weather.

**MET Analysis Nordic** is the analysis product, which contains the weather for a given hour.

**MET Forecast Nordic** is the most up-to-date forecast forward in time. Note that the forecast length can vary from 58 to 64 hours, depending on how recent the available model input is. Both datasets are updated every hour as new observations and model fields become available. The datasets cover Norway, Denmark, Sweden, Finland, and part of the Baltic countries.

The temperature field is fully tested and is used operationally on yr.no. The precipitation and wind fields are currently in test production. The remaining fields are identical to the model output, except resampled at 1 km.

Spatial grid
------------

The grid has a spacing of 1km. The coordinate reference system used is Lambert conformal conic and the proj4 string is
```+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06```.

Reruns
------------

We have rerun the post-processing for historical dates. The reruns are based on different generations of the NWP modelling system that was availabe at the time. The advantage of this rerun archive is that it offers a consistent set of filenames using a consistent domain, despite the underlying model data changing throughout the period.

| time period | background model | File type |
|:-----------:|:-----------------:|:---------:|
| 2020.02.04 - now | MEPS (ensemble, 30 members) | [ meps_lagged_6_h_subset_2_5km_<_date_>T<_hour_>Z.nc](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) |
| 2016.11.08 - 2020.02.03 | MEPS (ensemble, 10 members) | [ meps_extracted_2_5km_<_date_>T<_hour_>Z.nc](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) |
| 2014.06.18 - 2016.11.07 | MET AROME MetCoOp (deterministic) | [AROME_MetCoOp_<_hour_>_fp.nc_<_date_>](https://thredds.met.no/thredds/catalog/aromemetcoopstarc/catalog.html) |
| 2014.01.01 - 2014.06.17 | MET AROME MetCoOp (deterministic) | [arome_metcoop2_5km_<_date_>_<_hour_>.nc](https://thredds.met.no/thredds/catalog/aromemetcoopstarc/catalog.html) |
| 2013.09.17 - 2013.12.31 | MET AROME Norway (deterministic) | [AROME_Norway25_<_hour_>.nc_<_date_>](https://thredds.met.no/thredds/catalog/aromenorwayarchive/catalog.html) |

More information
----------------

Ivar Seierstad (ivaras@met.no)
Thomas Nipen (thomasn@met.no)
Cristian Lussana (cristianl@met.no)
