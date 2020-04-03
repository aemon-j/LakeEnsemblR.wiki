## Introduction
A key part of developing LakeEnsemblR was to develop a standardised format for model input data. This involved standard variable naming which includes units.

# Formatting Bathymetry data
The data needs to be a comma separated values (.csv) file where 0m is the surface and all depths are reported as positive. Area needs to be in meters squared.

Example
`Depth_meter,Area_meterSquared
0,3931000\n
1,3688025\n
2,3445050\n
3,3336093.492
4,3225992.455
5,3133491.11
6,3029720
7,2912240.997
8,2788136
9,2682466
...`