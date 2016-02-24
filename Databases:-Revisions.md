Setting revision limits with `curl` is pretty easy. With Replication Monitor we wanted to be able to set all dbs to the limits we wanted without mucking about in `bash` or `local.ini`.

Select the databases you want to update, right click and select `Database > Revisions` and then select the revision value from the popup menu. You can select from 1, 10, 100 or 1000. If you want some other value `git clone` and then PR a change.

Changing the revision limit value is a really good way to reduce the size of your database if you compact it after changing the value. If you replicate from the database be mindful that setting a low revision limit may cause unwanted behaviour.