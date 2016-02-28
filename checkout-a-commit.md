When debugging it is often useful to view the code at the time the bug occurred. In the same way, it may be useful to view the data when it was at that time. Commit checkout allows you to do that.

To check out the data at some given branch and commit, do this:

~~~
$someBranch = $domain->getBranchById($branchId);
$someCommit = $domain->getCommitById($commitId);

$domain->checkoutBranchCommit($someBranch, $someCommit);
~~~

After these commands, the data objects will load from the database will be in the state they had at the time of the commit. The same holds for queries on the database tables.

~~~
$rows = Context::getDB()->queryMultipleRows("
    SELECT * FROM " . $model->getCustomerTable() . "
");
~~~

The function _getCustomerTable_ returns a _snapshot_ of the branch $branch, as it was at the time of commit $commit. To make this happen, the library proceeds as follows:

* A snapshot object is created, with a snapshot id (a 22-byte random id)
* A table is created, including all records, that is a copy of the branch view.
* All commits from the head of the branch back to the requested commit are loaded. All diffs that belong to the object type at hand (here: Customer) are applied to the new table. The resulting table is called a snapshot.
* The name of the snapshot table (shapshot_<id>) is returned by _getCustomerTable_

The snapshot is saved. If the same page is requested again, it still exists.

To clean up the database, you can run the following command once a day, in a cron job

~~~
$domain->removeAllSnapshots();
~~~
