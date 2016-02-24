Replication Monitor supports a number of replication modes. Single replication is special since you can set the name of the target database to anything you want - all the other replication modes preserve the database name.

Single replication mode is activated when you select a single database for replication. The dialog displayed is shown below:
![Replicate a database to multiple targets](http://cdn.ripcordsoftware.com/images/replication-monitor/replication-monitor-multiple-targets.png)

The source database name is shown at the top of the dialog box. Below if the Remote check-box is selected you can enter the name of a remote server and port. The Target text box specifies the name the database will have when it is replicated. To add the local or remote target to the list click the Add button.

Replication options are:
* Continuous - all existing documents and any future changes are written to the target database(s). If this option is not selected the replication task finishes once all the documents in the database are replicated.
* Create - creates the database on the target system when replication starts.
* Drop First - Replication Monitor will drop the target database before creating the replication task.