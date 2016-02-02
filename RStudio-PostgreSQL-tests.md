This page details the initial tests used to check that the RStudio container is configured correctly and can access the PostgreSQL database.

The RStudio server has a configuration file readable from within RStudio listing the database name, host name, user name and password needed to connect to the PostgreSQL database.

    readRenviron("/data/environ")

    Sys.getenv(
        "POSTGRES_DATABASE"
        )

The RStudio server should already have the [RPostgreSQL](https://packages.debian.org/sid/r-cran-rpostgresql) package installed, which provides a DBI compliant driver for PostgreSQL.

    library(RPostgreSQL)

You should be able to use the environment variables from the configuration file to create a connection to the database without having to hard code the database name, user name or password in your R script.

    dbname <- Sys.getenv("POSTGRES_DATABASE")
    dbhost <- Sys.getenv("POSTGRES_HOSTNAME")
    dbuser <- Sys.getenv("POSTGRES_USERNAME")
    dbpass <- Sys.getenv("POSTGRES_PASSWORD")

    drv <- dbDriver("PostgreSQL")
    con <- dbConnect(drv, dbname=dbname, host=dbhost, user=dbuser, password=dbpass)

You can use the database connection to verify that the correct PostGIS version has been installed.

    data <- dbGetQuery(con, "SELECT postgis_full_version()")
    View(data)

        #
        # POSTGIS="2.1.4 r12966" GEOS="3.4.2-CAPI-1.8.2 r3921" ....
        #

The following R code concatenates the database name, hostname, user name and password from the environment variables to create creates a combined data source name (DSN) that can be used to connect to the database.

    implode <- function(..., sep='')
        {
        paste(..., collapse=sep)
        }

    pgdsn <- implode(
        c(
            "PG:dbname=",
            dbname,        
            " ",
            "host=",
            dbhost,        
            " ",
            "user=",
            dbuser,        
            " ",
            "password=",
            dbpass
            )
        )

At the current time, the GDAL package is not available as a compiled Debian package.
However, it is possible to download compile and install the package from within R.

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

The final test is to use the PostgreSQL driver and the data source name to export the data into a new table in the PostgreSQL database.

    writeOGR(
        states,
        pgdsn,
        layer_options = "geometry_name=geom",
        "states",
        "PostgreSQL"
        )

This table is can then be loaded into our GeoServer service as part of the test to check that the GeoServer service is configured correctly.

