![](https://raw.githubusercontent.com/usbr/PyForecast/master/Resources/Documentation/Pictures/Header.PNG)
### Version 2.0 Beta

Develop and analyze high-performing seasonal streamflow forecasts using PyForecast, developed by Reclamation's Great Plains Region. PyForecast takes advantage of multi-threading and multiple processor cores to analyze thousands of forecasts in minutes using cutting-edge statistical techniques. 

## Table of Contents
- Users Manual
    - [Installation & Updates](https://github.com/usbr/PyForecast/wiki/InstallUpdates)
    - [Software Overview](https://github.com/usbr/PyForecast/wiki/Overview)
        - [Summary Tab](https://github.com/usbr/PyForecast/wiki/Overview#summary-tab)
        - [Stations Tab](https://github.com/usbr/PyForecast/wiki/Overview#stations-tab)
        - [Data Tab](https://github.com/usbr/PyForecast/wiki/Overview#data-tab)
        - [Forecast Options Tab](https://github.com/usbr/PyForecast/wiki/Overview#forecast-options-tab)
        - [Regression Tab](https://github.com/usbr/PyForecast/wiki/Overview#regression-tab)
        - [Density Analysis Tab](https://github.com/usbr/PyForecast/wiki/Overview#density-analysis-tab)
    - [PyForecast Best Practices](https://github.com/usbr/PyForecast/wiki/BestPractices)
    - [Example Forecast Development](https://github.com/usbr/PyForecast/wiki/ExampleForecast)
- Scientific Background
    - [Datasets](https://github.com/usbr/PyForecast/wiki/Datasets)
        - [Snow Water Equivalent (SWE)](https://github.com/usbr/PyForecast/wiki/Datasets#snow-water-equivalent-swe)
        - [Air temperature & Precipitation](https://github.com/usbr/PyForecast/wiki/Datasets#air-temperature-and-precipitation)
        - [Streamflow](https://github.com/usbr/PyForecast/wiki/Datasets#streamflow)
        - [Soil Moisture](https://github.com/usbr/PyForecast/wiki/Datasets#soil-moisture)
        - [Climatic Indices and Teleconnections](https://github.com/usbr/PyForecast/wiki/Datasets#climatic-indices-and-teleconnections)
    - [Model Creation](https://github.com/usbr/PyForecast/wiki/Stats)
        - [Brute Force Selection](https://github.com/usbr/PyForecast/wiki/Stats#brute-force-model-evaluation)
        - [Parallelized Sequential Selection](https://github.com/usbr/PyForecast/wiki/Stats#parallelized-sequential-selection)
        - [Multiple Linear Regression](https://github.com/usbr/PyForecast/wiki/Stats#multiple-linear-regression)
        - [Principal Components Regression](https://github.com/usbr/PyForecast/wiki/Stats#principal-components-regression)
        - [Z Score Regression](https://github.com/usbr/PyForecast/wiki/Stats#z-score-regression)
        - General Regression Neural Network (In Development)
        - Gaussian Process Regression (In Development)
        - LASSO Regression (In Development)
        - [Data Transformations](https://github.com/usbr/PyForecast/wiki/Stats#data-transformations)
        - [Data filling and interpolation](https://github.com/usbr/PyForecast/wiki/Stats#data-filling-and-interpolation)
    - [Uncertainty and Forecast Distribution](https://github.com/usbr/PyForecast/wiki/Uncertainty)
        - [Normal Distribution](https://github.com/usbr/PyForecast/wiki/Uncertainty#normal-distribution)
        - [Student's t Distribution](https://github.com/usbr/PyForecast/wiki/Uncertainty#students-t-distribution)
        - [Log-normal Distribution](https://github.com/usbr/PyForecast/wiki/Uncertainty#log-normal-distribution)
        - [Generalized linear model (GLM)](https://github.com/usbr/PyForecast/wiki/Uncertainty#generalized-linear-model-glm)
        - [Composite distribution using kernel density estimation ](https://github.com/usbr/PyForecast/wiki/Uncertainty#composite-distribution-using-kernel-density-estimation-kde)
    - [Hindcasting](https://github.com/usbr/PyForecast/wiki/Hindcasting)
    - [Forecast disaggregation](https://github.com/usbr/PyForecast/wiki/FcstDisagg)
        - [Analog year](https://github.com/usbr/PyForecast/wiki/FcstDisagg#analog-year)
        - [Quantile mapping ](https://github.com/usbr/PyForecast/wiki/FcstDisagg#quantile-mapping)
        - [Downscaling using k-nearest neighbors](https://github.com/usbr/PyForecast/wiki/FcstDisagg#downscaling-using-k-nearest-neighbors)
- Appendices
    - [PyForecast Data Loaders](https://github.com/usbr/PyForecast/wiki/DataLoaders)

