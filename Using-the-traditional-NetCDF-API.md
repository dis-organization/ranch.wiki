Basic outline

```R
library(ncdf4)

## connection object (very old-fashioned)
nc <- nc_open("afile.nc")

## print out the header (like 'ncdump -h afile.nc')
print(nc)

## get dims, atts, vars etc. 

```

## Convert a long time series to a single file

Here's one way with the RNetCDF package.  The problems: 

* still needs attribute metadata
* probably should just use float
* if use ncdf4 apply with float type and compression (??)
* 

```R
library(RNetCDF)
library(raadtools)
sf <- sstfiles()
n <- nrow(sf)
#sf <- sf[seq(n), ]
nc <- create.nc("sst-avhrr-only-v2.nc", large = TRUE, clobber = TRUE)
dim.def.nc(nc, "time", n, unlim = TRUE)
dim.def.nc(nc, "lat", 720)
dim.def.nc(nc, "lon", 1440)
var.def.nc(nc, "time", "NC_FLOAT", "time")
var.def.nc(nc, "sst", vartype = "NC_SHORT", dimensions = c("lon", "lat", "time"))
var.def.nc(nc, "lon", "NC_FLOAT", "lon")
var.def.nc(nc, "lat", "NC_FLOAT", "lat")
att.put.nc(nc, "sst", "missing_value", "NC_SHORT", -999)

for (i in seq(n)) {
ncin <- open.nc(sf$fullname[i])
sst <- var.get.nc(ncin, "sst")
ice <- var.get.nc(ncin, "ice")
mask <- !is.na(ice)
sst[mask] <- NA_real_
if (i == 1) {
  var.put.nc(nc, "lon", var.get.nc(ncin, "lon"), 1, 1440)
  var.put.nc(nc, "lat", var.get.nc(ncin, "lat"))
}
if (i %% 100 == 0) {
  print(i)
 sync.nc(nc)
}
time <- var.get.nc(ncin, "time")
var.put.nc(nc, "sst", sst, c(1, 1, i), c(1440, 720, 1))
var.put.nc(nc, "time", time, i, 1)
close.nc(ncin)
}

close.nc(nc)


## finally, see the result
b <- brick("sst-avhrr-only-v2.nc")
plot(extract(b, 1e5)[1,])
plot(b[[1]])
```