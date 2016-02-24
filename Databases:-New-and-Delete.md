Creating a database is easy in Futon/Fauxton or with `curl`. In Replication Monitor right click in the database panel and select `Database > New`, you'll see this dialog:

![New database dialog](http://cdn.ripcordsoftware.com/images/replication-monitor/replication-monitor-new-database.png)

Give it a sensible name and you have a new db.

Deleting databases in Replication Monitor is more useful. Select as many databases as you'd like to delete (ctrl-a will select them all) and right click and select `Database > Delete`. You'll see something like this:

![Delete databases](http://cdn.ripcordsoftware.com/images/replication-monitor/replication-monitor-delete-multiple-databases.png)

If you remove the check next to the database name it won't be deleted when you press OK. 

Don't worry about deleting `_replicator` or `_users`, even if they are selected in the database panel you can't delete them - they don't show in the confirmation dialog.