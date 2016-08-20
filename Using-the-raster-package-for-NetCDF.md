Basics

```R
library(raster)

print(raster("afile.nc"))  ## same as 'ncdump -h afile.nc

## get the first 2D slice from a var

raster("afile.nc")

raster("afile.nc", varname = "specific_var")

## brick/stack/lvar etc. 

```

Multi-way arrays in NetCDF will return a single 2D slice to the `raster` function, you can get a specific band (slice from the 3rd dim) with 

```R
raster("afile.nc", varname = "specific_var", band = 2)
```

Or you can get all of them with

```R
b <- brick("afile.nc", varname = "specific_var")
```

If that is large in-memory, raster won't read it in just give you a handy object that will pull in the data when needed - but **NOTE** it's a bit too easy to ask for it to pull in too much, so knowing what's going on is important. 

If it works for your use case, it's best to apply band-subsetting first, and then spatial subsetting. 

```R
ex <- extent(xmin, xmax, ymin, ymax)

## pull out the 3rd "band", and crop it
bx <- crop(b[[3]], ex)

```

# Re-direction to "filename"

Most functions in raster have a filename argument, including "writeRaster" - but most functions will create  afile for you, which can help have a large job be paged sensibly out of memory. (But raster does a lot more than work with NetCDF, so it's not the ideal NetCDF memory manager - swings and roundabouts). 

```R
crop(bx, ex, filename = "anotherfile.nc")

## or GeoTIFF
crop(bx, ex, filename = "anotherfile.tif")

## or native raster (it's not Surfer "grd" . . .)
crop(bx, ex, filename = "anotherfile.grd")

```


# Writing

writeRaster

# Non-regular grids? 

If you see an  error along these lines, you can still read it with raster, use

```R

raster("afile.nc", varname = "specific_var", stopIfNotEqualSpaced = FALSE)

```

This is handy because the "index georeferencing" of (0, ncol, 0, nrow) is still pretty handy. See for example [this package](https://github.com/mdsumner/angstroms) - though be apprised its name will probably be changed soon. 


There are a lot of DB tricks that can be employed for NetCDF too, TBD. 