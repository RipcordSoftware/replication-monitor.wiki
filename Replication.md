The Replication Monitor was intended as a simple tool to replicate databases and view the performance of replication. It is now really a replication tool designed for mass replication workloads - the stuff that is painful with `curl` and not really possible in Futon or Fauxton.

In Replication Monitor you can:
* replicate a single database to multiple target servers - local or remote - with any name you want
* replicate multiple databases to single or multiple target servers
* replicate any remote database to the local server
* replications can be one-shot or continuous
* you can elect to drop the target database before replication or create the target if required

At some point we plan to add:
* delete any replication job
* show replication performance stats (docs/sec, etc.)
* clear out old replication jobs (errored, completed, etc.) from the _replicator database
* replicate only docs, only designs or any any custom replication filter JavaScript code

![Replicate a database to multiple targets](http://cdn.ripcordsoftware.com/images/replication-monitor/replication-monitor-multiple-targets.png)

![Replicate mutltiple databases to multiple targets](http://cdn.ripcordsoftware.com/images/replication-monitor/replication-monitor-batch-replication.png)

![Replication remote databases](http://cdn.ripcordsoftware.com/images/replication-monitor/replication-monitor-from-remote.png)