# Forecasting Best Practices
## Data 
### Which data should I include?
A primary goal behind PyForecast development is to eliminate unnecessary subjectivity and use reproducible, statistically defensible methods for forecast development.  To this end, PyForecast uses a search algorithm to determine "best" forecasting models. Also, [DelSole and Shukla, 2009](http://journals.ametsoc.org/doi/abs/10.1175/2008JCLI2414.1) discovered that variable pre-screening based on correlation with a prediction variable can result in model bias and artificial skill. We recommend erring toward inclusiveness rather than eliminating variables based on subjectivity.

However, it may be useful to eliminate related but not identical variables [(Helsel and Hirsch, 2002)](http://water.usgs.gov/pubs/twri/twri4a3/).  For example, air temperature and dewpoint temperature may describe nearly the same relationship but are slightly different.
   

### How many years of data should I use?
Stationarity?

### Should I use future variables?
Historically, Reclamation used future variables in its forecast regressions.  Models were trained using, for example, April through July accumulated precipitation for the forecasted year. This requires forecasters to predict accumulated precipitation for forecasting.  [Garen (1992)](https://ascelibrary.org/doi/abs/10.1061/%28ASCE%290733-9496%281992%29118%3A6%28654%29) examined this practice at Anderson Ranch Dam on the South Fork Boise River. Garen found that using only data known at forecast time improved forecast accuracy.   It is likely that using future variables decreases the prediction interval due to the significant uncertainty associated with predicting accumulated precipitation.

Because spring and summer precipitation can be an important component of runoff in the Western US, we suggest incorporating [teleconnection indicators](https://github.com/usbr/PyForecast/wiki/Datasets#climatic-indices-and-teleconnections) into PyForecast models.

### Should models maintain variables from month to month for forecast consistency?

## Model building

### Should I create a new model every year?

### How do I know if my assumption of linearity is true?

### Which regression technique should I select?

### Which model skill metric should I use?

### What cross-validation method should I use?

## Probability density functions

### How many models should I include in my density analysis?

### How should I select models for inclusion in my density analysis?
