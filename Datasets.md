# Datasets
The foundation of the seasonal statistical forecast models is the dataset used to train the model.  PyForecast uses the approach of examining a large dataset to determine the best predictive model without prescreening, which has been shown to result in artifical skill [(DelSole and Shukla, 2009).](http://cola.gmu.edu/people/Shukla%27s%20Articles/2009/Artificial%20Skill.pdf)  The datasets below are available for retrieval through PyForecast dataloaders and may be useful for forecast development.

## Snow Water Equivalent (SWE)
Most SWE measurement data can be found at the U.S. Department of Agriculture-Natural Resources Conservation Service's (NRCS) interactive map found [here.](https://www.nrcs.usda.gov/wps/portal/wcc/home/quicklinks/imap#version=104&elements=R&networks=!&states=!&counties=!&hucs=&minElevation=&maxElevation=&elementSelectType=all&activeOnly=true&activeForecastPointsOnly=false&hucLabels=false&hucIdLabels=false&hucParameterLabels=false&stationLabels=&overlays=&hucOverlays=&basinOpacity=100&basinNoDataOpacity=100&basemapOpacity=100&maskOpacity=0&mode=data&openSections=dataElement,parameter,date,basin,elements,location,networks&controlsOpen=true&popup=&popupMulti=&base=esriNgwm&displayType=station&basinType=6&dataElement=WTEQ&depth=-8&parameter=PCTMED&frequency=DAILY&duration=I&customDuration=1&dayPart=E&year=2019&month=6&day=6&monthPart=E&forecastPubMonth=6&forecastPubDay=1&forecastExceedance=50&seqColor=1&divColor=3&scaleType=D&scaleMin=&scaleMax=&referencePeriodType=POR&referenceBegin=1981&referenceEnd=2010&minimumYears=20&hucAssociations=true&lat=50.26&lon=-119.99&zoom=4.0)

Automated and manual SWE measurements are taken throughout the western United States.  The following sections describe these measurements.

### SNOTEL
The SNOTEL network is maintained by the U.S. Department of Agriculture-Natural Resources Conservation Service (NRCS). 
 SNOTEL monitors snowpack, precipitation, air temperature, and soil moisture in mountainous areas. These data are frequently used in statistically based forecasts.

The primary measurement from SNOTEL sites used for forecasting snowmelt-dominated basins is snow water equivalent (SWE).  SWE measures the water content of the snowpack.

[Automated Snow Monitoring-Natural Resources Conservation Service](https://www.wcc.nrcs.usda.gov/about/mon_automate.html)

British Columbia also collects automated snow measurements, which can be found [here.](https://www2.gov.bc.ca/gov/content/environment/air-land-water/water/water-science-data/water-data-tools/snow-survey-data/automated-snow-weather-station-data)

### Snow Course
NRCS also measures snowpack manually throughout the western United States at a number of locations.  Snow course measurements comprise a series of snowpack samples at a recurring interval, typically on or around the first of the month.  More information regarding snow courses can be found at:

[Manual Snow Monitoring: Natural Resources Conservation Service](https://www.wcc.nrcs.usda.gov/about/mon_manual.html)

Some state agencies also perform snow surveys, including: 

[California](https://water.ca.gov/Programs/Flood-Management/Flood-Data/Snow-Surveys)

[British Columbia](https://www2.gov.bc.ca/gov/content/environment/air-land-water/water/water-science-data/water-data-tools/snow-survey-data)

### SNODAS
[SNODAS](https://www.nohrsc.noaa.gov/nsa/) is a gridded product which blends remotely sensed and modeled snowpack data, as described in [(Carroll et al., 2006).](https://www.nohrsc.noaa.gov/technology/pdf/WSC_2006.pdf) PyForecast currently does not have the ability to incorporate SNODAS data in its forecasts.  The State of Colorado's [CDSS](http://snodas.cdss.state.co.us/app/index.html) processes SNODAS grids in a manner suitable for PyForecast ingestion.

## Air Temperature and Precipitation

Both gridded and point measurements of precipitation and air temperature may prove useful for forecasting streamflow.  According to ([NRCS, 2011](https://directives.sc.egov.usda.gov/OpenNonWebContent.aspx?content=32039.wba)), air temperature may indicate the acceleration or delay of snowmelt, and precipitation is directly related to runoff. Typically, these variables are accumulated over a specified timeframe.  For example, a forecaster may use mean winter air temperature and accumulated spring precipitation.

### Station Measurements

Station measurements of precipitation and air temperature are available through the National Climatic Data Center ([NCDC](https://www.ncdc.noaa.gov/)) and [NRCS](https://www.nrcs.usda.gov/wps/portal/wcc/home/quicklinks/imap#version=104&elements=R&networks=!&states=!&counties=!&hucs=&minElevation=&maxElevation=&elementSelectType=all&activeOnly=true&activeForecastPointsOnly=false&hucLabels=false&hucIdLabels=false&hucParameterLabels=false&stationLabels=&overlays=&hucOverlays=&basinOpacity=100&basinNoDataOpacity=100&basemapOpacity=100&maskOpacity=0&mode=data&openSections=dataElement,parameter,date,basin,elements,location,networks&controlsOpen=true&popup=&popupMulti=&base=esriNgwm&displayType=station&basinType=6&dataElement=WTEQ&depth=-8&parameter=PCTMED&frequency=DAILY&duration=I&customDuration=1&dayPart=E&year=2019&month=6&day=13&monthPart=E&forecastPubMonth=6&forecastPubDay=1&forecastExceedance=50&seqColor=1&divColor=3&scaleType=D&scaleMin=&scaleMax=&referencePeriodType=POR&referenceBegin=1981&referenceEnd=2010&minimumYears=20&hucAssociations=true&lat=50.26&lon=-119.99&zoom=4.0).

### PRISM

[PRISM](http://www.prism.oregonstate.edu/), or the Parameter-elevation Regressions on Independent Slopes Model, comprises a gridded daily meteorological dataset.  Values are derived as described in ([Daly et al., 1994](https://doi.org/10.1175/1520-0450(1994)033<0140:ASTMFM>2.0.CO;2)).  PRISM data are useful for developing basin-average accumulated precipitation and air temperature, which may more accurately represent basin conditions than point measurements.

### NRCC

The Northeast Regional Climate Center ([NRCC](http://www.nrcc.cornell.edu/)) also produces gridded precipitation and air temperature data.

### AgriMet

The Pacific Northwest region's AgriMet program([AgriMet](https://www.usbr.gov/pn/agrimet/)) produces station measurements and provides the weather data required to model evapotranspiration. Measurements include precipitation, air temperature, solar radiation, and wind speed.

## Streamflow
Streamflow data are necessary both as the dependent variable and as a predictor dataset.  According to ([NRCS, 2011](https://directives.sc.egov.usda.gov/OpenNonWebContent.aspx?content=32039.wba)), streamflow can be useful as an indicator of fall baseflow entering the winter snow accumulation season and of streamflow response in early spring.  Several state and federal agencies maintain streamflow databases.

### USGS

U.S. Geological Survey (USGS) maintains the National Water Information System ([NWIS](https://waterdata.usgs.gov/nwis)), a network of around 1.9 million sites in the U.S.

### Bureau of Reclamation

Each of Reclamation's regions maintains its own streamflow database.  

[Great Plains Region](https://www.usbr.gov/gp/hydromet/)-Reclamation typically forecasts inflows to its reservoirs.  Great Plains region calculates [daily reservoir inflow](https://www.usbr.gov/gp/hydromet/inflow.html) using a mass-balance approach, where inflow is equal to daily outflow minus daily change in reservoir storage. Therefore, calculated reservoir inflow is net gain, including evaporation and reservoir seepage.  

[Pacific Northwest Region](https://www.usbr.gov/pn/hydromet/select.html)-The Pacific Northwest region calculates [daily reservoir inflow](https://www.usbr.gov/pn/hydromet/datamenu.html) using a mass-balance approach, where inflow is equal to daily outflow minus daily change in reservoir storage. Therefore, calculated reservoir inflow is net gain, including evaporation and reservoir seepage.  

### State of Colorado

The State of Colorado maintains a streamflow database [here.](https://dwr.state.co.us/Surfacewater/default.aspx)

### State of Oregon

The [Oregon Water Resources Department (OWRD)](https://apps.wrd.state.or.us/apps/sw/hydro_near_real_time/) maintains a streamflow database.

### State of Wyoming

The State of Wyoming maintains a database of surface water measurements.  Data can be accessed through the [State Engineer's Office.](http://seoflow.wyo.gov/)


## Soil Moisture
Antecedent soil moisture can impact runoff (e.g., [Penna et al., 2011](https://www.hydrol-earth-syst-sci.net/15/689/2011/hess-15-689-2011.pdf)).  NRCS measures soil moisture through its [Soil Climate Analysis Network (SCAN)](https://www.wcc.nrcs.usda.gov/about/mon_scan.html) at depths of 2, 4, 8, 20, and 40 inches. Because soil moisture can impact runoff, soil moisture measurements may prove useful for forecasting streamflow volumes.

## Climatic Indices and Teleconnections
A number of teleconnections impact weather in the Western U.S., and may prove useful for seasonal statistical forecasting.  Indices of the El Niño Southern Oscillation have been shown to provide predictive skill in the Klamath basin in Oregon [(Kennedy et al., 2009).](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.177.2614&rep=rep1&type=pdf) Brief descriptions of teleconnections and indices pertinent to Western U.S. weather and climate appear below.

### El Niño Southern Oscillation (ENSO)

Indicators of the ENSO have shown value in forecasting in the Western United States [(NRCS, 2011)](https://directives.sc.egov.usda.gov/OpenNonWebContent.aspx?content=32039.wba). ENSO has been shown to impact winter precipitation and air temperature, with general patterns shown in the figure below. Typically, La Niña years result in colder, wetter winters for the Northwest, and El Niño years result in wetter winters in Southwest and warmer winters in the Northwest. These impacts may result in snowpack accumulation trends for Western US basins.

![From NOAA, 2019.](https://github.com/usbr/PyForecast/blob/master/Resources/Documentation/Pictures/elnino.jpg)

_ENSO impacts to U.S. winter jet stream and climate.  From [(NOAA, 2019).](https://www.climate.gov/news-features/featured-images/how-el-ni%C3%B1o-and-la-ni%C3%B1a-affect-winter-jet-stream-and-us-climate)_

### Arctic Oscillation (AO)
The AO describes the state of atmospheric circulation over the arctic. According to [the North Carolina Climate Office](https://climate.ncsu.edu/climate/patterns/nao), positive AO is associated with warmer winters in the United States, whereas colder winters arrive with negative AO.  Data are available through the [Climate Prediction Center.](https://www.cpc.ncep.noaa.gov/products/precip/CWlink/daily_ao_index/ao.shtml)

![Negative AO impacts on United States.](https://github.com/usbr/PyForecast/blob/master/Resources/Documentation/Pictures/AO_COLD_2.gif)
![Positive AO impacts on United States.](https://github.com/usbr/PyForecast/blob/master/Resources/Documentation/Pictures/AO_WARM_2.gif)

_ Images from National Geographic Magazine, March 2000; Sources: Doug Martinson, Wieslaw Maslowski, David Thompson, and John M. Wallace, via [North Carolina Climate Office](https://climate.ncsu.edu/climate/patterns/nao)_

### Madden-Julian Oscillation (MJO)
According to [(Gottschalk, 2015)](https://www.climate.gov/news-features/blogs/enso/what-mjo-and-why-do-we-care) _...[The MJO] can have dramatic impacts in the mid-latitudes. Several times a year the MJO is a strong contributor to various extreme events in the United States, including Arctic air outbreaks during the winter months across the central and eastern portions of the United States._ Similar to ENSO, the MJO occurs in the tropics.  However, the MJO is transient whereas ENSO is stationary, and the MJO occurs over shorter periods than the seasonal ENSO.

### Palmer Drought Severity Index (PDSI)
PDSI is a general indicator of how wet or dry a region is over long-term periods.  It is based on temperature data and a water balance model.  According to [Dai, Aiguo & National Center for Atmospheric Research Staff (Eds), 2017](https://climatedataguide.ucar.edu/climate-data/palmer-drought-severity-index-pdsi) "Monthly PDSI values do not capture droughts on time scales less than about 12 months."

### Standardized Precipitation Index (SPI)
[Information regarding SPI can be found here.](https://climatedataguide.ucar.edu/climate-data/standardized-precipitation-evapotranspiration-index-spei)

## References

Carroll, T., Cline, D., Olheiser, C., Rost, A., Nilsson, A., Fall, G., … Li, L. (2006). NOAA’S NATIONAL SNOW ANALYSES. 14.
Daly, C., Neilson, R. P., & Phillips, D. L. (1994). A Statistical-Topographic Model for Mapping Climatological Precipitation over Mountainous Terrain. Journal of Applied Meteorology, 33(2), 140–158. https://doi.org/10.1175/1520-0450(1994)033<0140:ASTMFM>2.0.CO;2

[Dai, Aiguo & National Center for Atmospheric Research Staff (Eds)](https://climatedataguide.ucar.edu/climate-data/palmer-drought-severity-index-pdsi). Last modified 12 Jul 2017. "The Climate Data Guide: Palmer Drought Severity Index (PDSI)." Retrieved from https://climatedataguide.ucar.edu/climate-data/palmer-drought-severity-index-pdsi.

Kennedy, A. M., Garen, D. C., & Koch, R. W. (2009). The association between climate teleconnection indices and Upper Klamath seasonal streamflow: Trans-Niño Index. Hydrological Processes, 23(7), 973–984. https://doi.org/10.1002/hyp.7200

Lindsay, R. (2017, September 18). How El Niño and La Niña affect the winter jet stream and U.S. climate. Retrieved June 11, 2019, from https://www.climate.gov/news-features/featured-images/how-el-ni%C3%B1o-and-la-ni%C3%B1a-affect-winter-jet-stream-and-us-climate
Natural Resources Conservation Service, U. S. D. of A. (2011). Part 622 Snow Survey and Water Supply Forecasting, Chapter 7: Water Supply Forecasting. In National Engineering Handbook (Amendment 41, p. 13). Retrieved from https://directives.sc.egov.usda.gov/OpenNonWebContent.aspx?content=32039.wba

Penna, D., Tromp-van Meerveld, H. J., Gobbi, A., Borga, M., & Dalla Fontana, G. (2011). The influence of soil moisture on threshold runoff generation processes in an alpine headwater catchment. Hydrology and Earth System Sciences, 15(3), 689–702. https://doi.org/10.5194/hess-15-689-2011



