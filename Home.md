This wiki describes the numerical weather prediction (NWP) forecast products at MET Norway, and how to use them. This are gridded data provided in NetCDF file format. If you are interested in a weather forecast for a single point, check out our [locationforecast api](https://api.met.no/weatherapi/locationforecast/2.0/documentation), which provides data in json format. For messages on planned maintenance and incidents, consider subscribing to our [status page](https://status.met.no/).

## Available products
We provide forecast data for the Nordics from our [thredds server](https://thredds.met.no/thredds/metno.html). We deliver both the most recent operational forecasts and an archive of past forecasts.

We run two weather forecasting systems at MET Norway: The MetCoOp Ensemble Prediction System (**MEPS**) covers Scandinavia and Finland and **AROME-Arctic** covers Svalbard and surrounding areas. These models provide a wealth of parameters.

In addition, we provide a set of **post processed products**, which includes a limited number of surface variables that have been statistically adjusted based on available observations collected in real-time. These products form the basis of the forecasts on Yr and are considered our best estimate for the parameters they provide.

## Which product is right for me?
If you need data for basic surface parameters (temperature, precipitation, wind, humidity, pressure, incoming solar radiation), then use the **post-processed** dataset. If you need multiple ensemble realizations, or special weather parameters use the **MEPS** dataset, and if you need data for the Arctic, use the **AROME Arctic** dataset.

A basic description of the contents and structure of the model files are given [here](https://github.com/metno/NWPdocs/wiki/Files)

**Archive strategy** for MEPS / AROME-Arctic data are described [here](https://github.com/metno/NWPdocs/wiki/MEPS-archive). 



## Comments and questions

Missing information or unclear information is welcome as suggestions in the [issues-page](https://github.com/metno/NWPdocs/issues)


