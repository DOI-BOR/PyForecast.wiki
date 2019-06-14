# Forecast Disaggregation

Frequently, the seasonal forecast volume must be temporally disaggregated to a monthly or daily timestep.  Three potential methods are proposed for forecast disaggregation.  

## Analog year

The analog year approach is frequently used by forecasters for forecast disaggregation (eg., [Boroughs, 2013](http://w3.spa.usace.army.mil/urgwom/documentation/URGWOM_UserManual_v5-0-2_Sept-2013_Final.pdf)). In this approach, the forecaster selects a year thought to be similar to the current runoff year and scales the analog year to match the seasonal forecast volume.

Using an analog year approach is subjective and may result in cognitive biases by the forecaster due to the availability heuristic ([Tversky and Kahneman, 1974](http://adsabs.harvard.edu/abs/1974Sci...185.1124T)).

## quantile mapping
## Downscaling using k-nearest neighbors