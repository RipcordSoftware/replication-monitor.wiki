The Replication Monitor was intended as a simple tool to replicate databases and view the performance of replication. It is now really a replication tool designed for mass replication workloads - the stuff that is painful with `curl` and not really possible in Futon or Fauxton.

In Replication Monitor you can:
* replicate a [single](https://github.com/RipcordSoftware/replication-monitor/wiki/Replication:-Single-Database) database to multiple target servers - local or remote - with any name you want
* replicate [multiple](https://github.com/RipcordSoftware/replication-monitor/wiki/Replication:-Multiple-Databases) databases to single or multiple target servers
* replicate any [remote](https://github.com/RipcordSoftware/replication-monitor/wiki/Replication:-From-Remote) database to the local server
* replications can be one-shot or [continuous](https://github.com/RipcordSoftware/replication-monitor/wiki/Replication:-Options)
* you can elect to [drop](https://github.com/RipcordSoftware/replication-monitor/wiki/Replication:-Options) the target database before replication or create the target if required

At some point we plan to add:
* delete any replication job
* show replication performance stats (docs/sec, etc.)
* clear out old replication jobs (errored, completed, etc.) from the _replicator database
* replicate only docs, only designs or any any custom replication filter JavaScript code

## How it works
Replication Monitor does not actually perform any replication. It writes a document to the special `_replicator` database which causes CouchDB, PouchDB or Cloudant to start a replication task. The document looks something like this:

```json
{ 
    "source": "mydb", 
    "target": "http://remote.server.com:5984/mydb", 
    "create": true, 
    "continuous": true 
}
```
You can view replication documents in Futon or Fauxton by navigating to the `_replicator` database.

The CouchDB team explain it well on their [web site](http://docs.couchdb.org/en/1.6.1/replication/intro.html).