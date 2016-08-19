Basic outline

```R
library(ncdf4)

## connection object (very old-fashioned)
nc <- nc_open("afile.nc")

## print out the header (like 'ncdump -h afile.nc')
print(nc)

## get dims, atts, vars etc. 

```