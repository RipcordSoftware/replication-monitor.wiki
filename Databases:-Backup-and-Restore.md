With Replication Monitor you can backup and restore databases very easily. Select a database, right click and then select `Database > Backup` - that is it.

Backup/Restore isn't standard CouchDB functionality so what just happened?

Replication Monitor created a local replication task for your database and you'll find you now have a new database with the name prefix `backup$`. So if you had selected to backup `mystuff` you'll now have `backup$mystuff` which is a copy of the original database.

If you use `curl` with CouchDB you'll now be saying "*this is old news, I've been doing that kind of thing for years*". Yup, small labour save right? Ok now select all the databases (ctrl+a) and right click - you can backup *all* the selected databases by clicking on `Backup` this time.

Restoring is also easy, select a backup database (a database with the name prefix `backup$`) and right click and then select `Database > Restore` and a replication task will a restore your database. Unfortunately you can't group select backup databases, you have to do them one at a time.

<u>And now a warning</u>: if you backup a database and a previous backup exists it will be **overwritten**. The same applies to restore, select `backup$mystuff` and click Restore and the `mystuff` database will be deleted and the backup will be copied back by the replicator.

<u>PouchDB users</u>: Backup/Restore is disabled when you are connected to a PouchDB server since it doesn't support local replication. If you create a local replication task on PouchDB may find you break your install.