## Introduction
A key part of developing LakeEnsemblR was to develop a standardised format for model input data. This involved standard variable naming which includes units.

# Formatting Bathymetry data
The data needs to be a comma separated values (.csv) file where 0m is the surface and all depths are reported as positive. Area needs to be in meters squared.

Example
```{r}
Depth_meter,Area_meterSquared
test
test
```