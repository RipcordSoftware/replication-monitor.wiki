Replication Monitor can compact your databases to keep them nice and healthy. Simply select the databases you want to compact, right click and select `Database > Compact`. That is it.

If you have `Auto Update` enabled you'll see your database show as `Compacting` in Replication Monitor or in the task list in Futon or Fauxton.

If you are connected to a Cloudant database you won't be able to select Compact - apparently IBM have some special on-the-fly compaction and don't support the CouchDB Compaction API.