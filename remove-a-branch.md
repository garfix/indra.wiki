To remove a branch, use 

~~~
$domain->removeBranch($branch);
~~~

This performs the following actions:

* Remove the branch view record
* Remove the branch view table if no other branch still uses it.
* Remove all commits that are only part of this branch.

The use case for this is that you can allow arbitrary users to make changes to your database, in a separate branch. An authorized user either accepts the change (and merges the branch into Master) or rejects it. In both cases the branch needs to be removed, but the commits will only be kept in the database when the branch is merged.
