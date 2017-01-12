## NetCDF general concepts

* **Variables** this is the bulk data, stored in *arrays*
* **Dimensions** these define the *shape* and *size* of the **variable**
* **Attributes** these store *metadata* that give *meaning* to the **variables** and their **dimensions**

A specific example could be a map of sea surface temperature, for the entire globe at 1-degree resolution. 

* the variable is the 360x180x1 temperature values in a matrix/array
* the dimensions are "longitude" (with length 360) and "latitude" (with length 180) and a single time step (we know when we measured the values)
* the attributes store the extra details we need to find the values for each step in the dimensions, the units of the temperature measurement, the units of the dimension values, and **global** metadata about who measured it and how. 



* start with ncdump
* then you want to know about ncgen
* explore directly with Panoply

## Language specifics

Python, R, Matlab all have multiple ways of reading and interacting with NetCDF. 



## Several example files

Pick the big targets that cover a big range of kinds of files and kinds of data. 

* Terrestrial and marine remote sensing
* Model output
* Multiple variables
* Regular grids, curvilinear grids
* Time series across files

## Specific tools

* ncdump
* nco
* Python and the libs, Dr. Climate on the Python stack: https://drclimate.wordpress.com/2016/10/04/the-weatherclimate-python-stack/
* R and ncdf4, raster
* GDAL
* Matlab

