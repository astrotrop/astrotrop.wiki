When reading or writing data to or from a database _rgdal_ commands such as [writeOGR()](http://www.inside-r.org/packages/cran/rgdal/docs/writeOGR) expect a data source name (DSN) parameter containing all the database connection details in a single text string. 

The following R code concatenates the database name, hostname, user name and password to create a data source name (DSN).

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

The result is a single text string containing the database connection details.

    pgdsn
    [1] "PG:dbname=######## host=######## user=######## password=########"

This string can then be passed as the dsn parameter to the  _rgdal_ command.

    writeOGR(
        states,
        pgdsn,
        layer_options = "geometry_name=geom",
        "states",
        "PostgreSQL"
        )


