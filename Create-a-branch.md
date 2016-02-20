To create a new branch, use this code:

~~~
$domain = new Domain();
$branch = $domain->startNewBranch();
~~~

This creates a new branch from the latest commit of the active branch. 

From here on the two branches will diverge. Any commit in the script will be done in the new branch.

To save the branch's id for later, use

~~~
$branchId = $branch->getBranchId();
~~~

To start an existing branch use either

~~~
$branch = $domain->startBranch($branch);
~~~
or
~~~
$branch = $domain->startBranchById($branchId);
~~~
