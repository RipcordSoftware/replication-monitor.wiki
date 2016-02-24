Replication Monitor supports a few standard CouchDB replication options and a few other bits which you should understand to get the results you want.

## Continuous
All existing documents and any future changes are written to the target database(s). Essentially a continuous replication job never stops unless you intervene.

If this option is not selected the replication task finishes once all the documents in the database are replicated.

## Create
Sets the replication task to create the database on the target system when replication **starts**. This setting requires that the replication job stores your user credentials in order to create the database.

## Drop First
Replication Monitor will drop the target database if it exists and will create a new database before creating the replication task and replicating the data into the database.