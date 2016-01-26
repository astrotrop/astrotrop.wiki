This page details the initial tests used to check that the RStudio container is configured correctly.

The RStudio server has a configuration file readable from within RStudio listing the hostname, username and password needed to connect to the PostgreSQL database.

    readRenviron("/data/environ")

    Sys.getenv(
        "POSTGRES_DATABASE"
        )

The RStudio server should already have the [RPostgreSQL](https://packages.debian.org/sid/r-cran-rpostgresql) package installed, which provides a DBI compliant driver for PostgreSQL.

    library(RPostgreSQL)

You should be able to use the environment variables from the configuration file to create a connection to the database without having to hard code the database username or password in your R script.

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

The following R code concatenates the hostname, database name, user name and password from the environment variables to create creates a combined data source name (DSN) that can be used to connect to the database.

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




