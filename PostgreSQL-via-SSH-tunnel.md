This wiki page describes how to use a [SSH tunnel](https://en.wikipedia.org/wiki/Tunneling_protocol) to connect to the PostgreSQL database container.

The first step is connect to the server, using the `-L` command line option to add a tunnel linking port 5432 on your local machine to port 5432 on the database server.

    [user@laptop]
    ssh -L 5432:postgis:5432  USERNAME@postgis-04.metagrid.xyz

The first time you connect, your local client should prompt you for the pass phrase to access your private key.

Leaving the tunnel connection open, launch the PostgreSQL client in another window and use the `--host` option to tell it to connect to port 5432 on the local machine rather than the remote server.

    [user@laptop]
    psql \
        --host localhost \
        --username "postgisuser" \
        --dbname "postgisdata"

The client should prompt you for the database password. Enter the password and check that you can connect.

    Password for user postgisuser: 
    psql (9.4.5)
    Type "help" for help.

    postgisdata=# 

        \l
        \dt
        \q

From the client's perspective it thinks it is connected to a database on the local machine, but underneath, the SSH tunnel is catching any network traffic on local port 5432 and sending it to the remote server via an encrypted connection.

If you leave the tunnel connection open, you should be able to connect and disconnect multiple clients to the database. The only difference is that you need to tell the clients to connect to the local end of the tunnel by specifying `localhost` as the database hostname.

You can make the tunnel command simpler to use by adding an alias for the tunnel connection to your local SSH configuration.

    [user@laptop]
    gedit "${HOME:?}/.ssh/config" &

    +   Host astrotrop-postgis-tunnel
    +       User USERNAME
    +       PasswordAuthentication no
    +       HostName postgis-04.metagrid.xyz
    +       IdentityFile ~/.ssh/PRIVATE-KEY
    +       LocalForward 5432 postgis:5432

You should now be able to create the tunnelled connection using the alias rather than the long command.

    [user@laptop]
    ssh astrotrop-postgis-tunnel


