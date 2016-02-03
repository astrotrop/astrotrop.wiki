On the RStudio server, R has can read a text file on the server listing the database name, host name, user name and password needed to connect to the PostgreSQL database.

    POSTGRES_DATABASE=########
    POSTGRES_HOSTNAME=########
    POSTGRES_USERNAME=########
    POSTGRES_PASSWORD=########

The values from the text file can be read from inside R by reading the text file as a set of environment variables.  

    readRenviron("/data/environ")

    Sys.getenv(
        "POSTGRES_DATABASE"
        )

The RStudio server should already have the [RPostgreSQL](https://packages.debian.org/sid/r-cran-rpostgresql) package installed, which provides a DBI compliant driver for PostgreSQL.

    library(RPostgreSQL)

Once this library has been loaded you should be able to use the environment variables from the configuration file to connect to the database without having to hard code the database name, user name or password in your R script.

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

