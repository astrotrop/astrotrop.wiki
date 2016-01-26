This wiki page describes how to use a [SSH tunnel](https://en.wikipedia.org/wiki/Tunneling_protocol) to connect to the PostgreSQL database container.

First step is to verify that you can connect to the server using your SSH keys. Login, list the home directory and exit.

    [user@laptop]
    ssh <USERNAME>@postgis-04.metagrid.xyz

        ls -al
        exit

The first time you connect, your local client should prompt you for the pass phrase to access your private key.

Next, re-connect to the server adding a SSH tunnel connecting local host port 5432 to port 5432 on the PostgreSQL database container.

    [user@laptop]
    ssh -L 5432:postgis:5432  <USERNAME>@postgis-04.metagrid.xyz

Leaving the SSH connection open and try launching the PostgreSQL client in another window.

    [user@laptop]
    psql \
        --host localhost \
        --username "postgisuser" \
        --dbname "postgisdata"

The client should prompt you for the database password. Enter the password and check that you can connect.




You can add an alias for the tunnel connection to your local client configuration.

    [user@laptop]
    gedit "${HOME:?}/.ssh/config" &

    +   Host astrotrop-postgis-tunnel
    +       User USERNAME
    +       PasswordAuthentication no
    +       HostName postgis-04.metagrid.xyz
    +       IdentityFile ~/.ssh/PRIVATE-KEY
    +       LocalForward 5432 postgis:5432

You should now be able to create the tunnel using the alias.

    ssh astrotrop-postgis-tunnel
