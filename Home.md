The Replication Monitor is a GTK+ desktop tool for AvanceDB, CouchDB, PouchDB, IBM Cloudant and any other database which supports the CouchDB REST API.

While Futon and Fauxton are great UIs for basic database management they aren't so good for managing multiple boxes, replicating databases and a bunch of other trivial housekeeping stuff.

![Replication Monitor main window](http://cdn.ripcordsoftware.com/images/replication-monitor/replication-monitor-debian8.png)

Replication Monitor is good for:
* Replicating multiple databases across many servers
* Handling multiple account credentials (we inject this into replication jobs for you)
* Deleting multiple databases
* Compacting multiple databases
* Backing up and restoring databases

Replication can be as easy as selecting a group of databases and dragging them on to the target server window.

Designed to run on Linux/Gnome it will also run on Windows and OSX. The basic requirement is an installation of Python 3 and GTK+ libraries.