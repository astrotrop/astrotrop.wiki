At the current time, the GDAL package is not available as a compiled Debian package.
However, the following code will download, compile and install the package from within R.

    install.packages("rgdal")

        #
        # Installing package into ‘/usr/local/lib/R/site-library’
        # ....

Once the GDAL package has been compiled and installed it can be loaded as a normal library package.

    library(rgdal)

        #
        # Loading required package: sp
        # rgdal: version: 1.1-3, (SVN revision 594)
        # Geospatial Data Abstraction Library extensions to R successfully loaded]
        # ....

The server configuration includes a copy of the test data created for the [Working with PostGIS from R](https://rpubs.com/dgolicher/6373) tutorial.

With the GDAL package installed, R should be able to read and understand a shapefile.

    states<-readOGR('/data/geostats/shapefiles','mex_states')

        #
        # OGR data source with driver: ESRI Shapefile 
        # Source: "//data/geostats/shapefiles", layer: "mex_states"
        # with 51 features
        # It has 15 fields
        #

Plot the data and make sure that it displays correctly.

    plot(states)
    box()
    axis(1)
    axis(2)
    grid()

