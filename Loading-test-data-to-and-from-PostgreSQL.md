Read the database settings from a configuration file on the server.

    readRenviron("/data/environ")

    dbname <- Sys.getenv("POSTGRES_DATABASE")
    dbhost <- Sys.getenv("POSTGRES_HOSTNAME")
    dbuser <- Sys.getenv("POSTGRES_USERNAME")
    dbpass <- Sys.getenv("POSTGRES_PASSWORD")
    pgdsn  <- Sys.getenv("POSTGRES_DATANAME")

Test the ODBC driver.

    #
    # Load the ODBC driver.
    # https://packages.debian.org/sid/r-cran-rodbc
    library(RODBC)

    #
    # Connect to the database using ODBC.
    con <- odbcConnect(dbname)

    #
    # Run some test queries.
    sqlQuery(con, "SELECT version();")
    sqlQuery(con, "SELECT postgis_full_version()")

Test the PostgreSQL driver.

    #
    # Load the PostgreSQL driver.
    # https://packages.debian.org/sid/r-cran-rpostgresql
    library(RPostgreSQL)

    #
    # Connect to the database using the PostgreSQL driver.
    drv <- dbDriver("PostgreSQL")
    con <- dbConnect(drv, dbname=dbname, host=dbhost, user=dbuser, password=dbpass)

    #
    # Run some test queries.
    dbGetQuery(con, "SELECT version()")
    dbGetQuery(con, "SELECT postgis_full_version()")

Install the GDAL tools.

    #
    # The Debian package has issues, so we need to install the R package here.
    install.packages("rgdal")

        #
        # Installing package into ‘/usr/local/lib/R/site-library’
        # ....

    #
    # Load the GDAL library.
    library(rgdal)

        #
        # Loading required package: sp
        # rgdal: version: 1.1-3, (SVN revision 594)
        # Geospatial Data Abstraction Library extensions to R successfully loaded]
        # ....

Import a test shapefile into R.
 
    #
    # Import the test shapefiles.
    states<-readOGR('/data/geostats/shapefiles','mex_states')

        #
        # OGR data source with driver: ESRI Shapefile 
        # Source: "//data/geostats/shapefiles", layer: "mex_states"
        # with 51 features
        # It has 15 fields
        #

Plot the test data.

    plot(states)
    box()
    axis(1)
    axis(2)
    grid()

Write the test data into our database. Note the OGR functions use the PostgreSQL driver and `pgdsn` string to connect to the database.

    writeOGR(
        states,
        pgdsn,
        "mexican_states",
        "PostgreSQL"
        )

Read the data back from our database.

    readOGR(
        pgdsn,
        "mexican_states"
        );
