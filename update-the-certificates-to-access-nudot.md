You need sudo access on nudot to do this.

Go to nudot.

Generate a self-signed certificate:

```
openssl req -new -x509 -days 365 -nodes -text -out server.crt -keyout server.key -subj "/CN=dbhost.nudot.lns.mit.edu"
```

That will generate: `server.crt` and `server.key`.

changed their permissions:

    chmod 600 server.crt 
    chmod 600 server.key

put them into the postgres config area

    sudo cp server.crt /var/lib/postgresql/9.5/main/
    sudo cp server.key /var/lib/postgresql/9.5/main/

restart the postgres db

    sudo /etc/init.d/postgresql restart

you should see something like:

    [ ok ] Restarting postgresql (via systemctl): postgresql.service.

copy the server.crt and server.key to `/cluster/tufts/wongjiradlab/certs/`

tell people to copy these files into their `~/.postgres/` folder as

    ~/.postgres/postgres.crt
    ~/.postgres/postgres.key

that should do it. to test if you can log in:

    psql -h nudot.lns.mit.edu -U tufts-pubs procdb_test

you should see something like:

```
[twongj01@login001 pubs]$ psql -h nudot.lns.mit.edu -U tufts-pubs procdb_test
psql (8.4.20, server 9.5.14)
WARNING: psql version 8.4, server version 9.5.
         Some psql features might not work.
SSL connection (cipher: ECDHE-RSA-AES256-GCM-SHA384, bits: 256)
Type "help" for help.

procdb_test=# 
```

    