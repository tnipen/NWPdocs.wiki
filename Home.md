This wiki describes the numerical weather prediction (NWP) forecast products at MET Norway, and how to use them. These are gridded data provided in NetCDF file format. If you are interested in a weather forecast for a single geographical point, check out our separate JSON API at [api.met.no](https://api.met.no/weatherapi/locationforecast/2.0/documentation). For messages on planned maintenance and incidents, consider subscribing to our status page at [status.met.no](https://status.met.no/).

## Available products
We provide forecast data for the Nordics from our [thredds server](https://thredds.met.no/thredds/metno.html). We deliver both the most recent operational forecasts and an archive of past forecasts. The products are described in detailed in the links in the side menu.

We run two weather forecasting systems at MET Norway: The MetCoOp Ensemble Prediction System (**MEPS**) covers Scandinavia and Finland and **AROME-Arctic** covers Svalbard and surrounding areas. These models provide a wealth of parameters.

In addition, we provide a set of **post processed products**, which includes a limited number of surface variables that have been statistically adjusted based on available observations collected in real-time. These products form the basis of the forecasts on Yr and are considered our best estimate for the parameters they provide.

![DomainMap](images/domainsshort.png)
<img src="images/domainsshort.png" alt="drawing" width="200"/>


## Which product is right for me?
If you need data for basic surface parameters (temperature, precipitation, wind, humidity, pressure, incoming solar radiation), then use the **post-processed** dataset. If you need multiple ensemble realizations, or special weather parameters use the **MEPS** dataset. If you need data for the Arctic, use the **AROME Arctic** dataset.

## Comments and questions

We welcome comments on the content in this wiki, such as missing or unclear information. Please file an issue in the [issues tracker](https://github.com/metno/NWPdocs/issues).

## Domains


Here are shown the domains for the different model outputs: 

![DomainMap](images/domainsshort.png)

Framed by the Blue contour is Arome Arctic, Green is MEPS, and Red  is the YR-product domain (Accessible as Postproduced).


