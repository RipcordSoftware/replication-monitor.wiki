Replication Monitor supports a few standard CouchDB replication options and a few other bits which you should understand to get the results you want.

## Continuous
All existing documents and any future changes are written to the target database(s). Essentially a continuous replication job never stops unless you intervene.

If this option is not selected the replication task finishes once all the documents in the database are replicated.

## Create
Creates the database on the target system when replication starts.

## Drop First
Replication Monitor will drop the target database before creating the replication task.