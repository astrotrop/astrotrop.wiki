This wiki page describes how to use a [SSH tunnel](https://en.wikipedia.org/wiki/Tunneling_protocol) to connect to the PostgreSQL database container.

First step is to verify that you can connect to the server using your SSH keys. Login, list the home directory and exit.

    [user@laptop]
    ssh <USERNAME>@postgis-04.metagrid.xyz

        ls -al
        exit

The first time you connect, your local client should prompt you for the pass phrase to access your private key.

Exit the test connection and then re-connect to the server, adding a tunnel linking port 5432 on your local machine to port 5432 on the PostgreSQL database container.

    [user@laptop]
    ssh -L 5432:postgis:5432  <USERNAME>@postgis-04.metagrid.xyz

Leaving the tunnel connection open, try launching the PostgreSQL client in another window.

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

If you leave the tunnel connection open, you should be able to connect and disconnect multiple clients to the database. The only real difference is that you tell the clients to connect to the local end of the tunnel by specifying `localhost` as the database hostname.

If you use this technique a lot, then you can make it simpler to use by adding an alias for the tunnel connection to your local client configuration.

    [user@laptop]
    gedit "${HOME:?}/.ssh/config" &

    +   Host astrotrop-postgis-tunnel
    +       User USERNAME
    +       PasswordAuthentication no
    +       HostName postgis-04.metagrid.xyz
    +       IdentityFile ~/.ssh/PRIVATE-KEY
    +       LocalForward 5432 postgis:5432

You should now be able to create the tunnel using the alias.

    [user@laptop]
    ssh astrotrop-postgis-tunnel

