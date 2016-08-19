Basics

```R
library(raster)

print(raster("afile.nc"))  ## same as 'ncdump -h afile.nc

## get the first 2D slice from a var

raster("afile.nc")

raster("afile.nc", varname = "specific_var")

## brick/stack/lvar etc. 

```