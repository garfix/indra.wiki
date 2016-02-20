Given a branch-id and commit index (the location of a commit in a branch), undo a commit with

~~~
$commit = $domain->getCommitById($branchId, $commitIndex);
$domain->revertCommit($commit);
~~~

This creates a new commit (a "merge commit") in the active branch. This commit reverses the changes made in $commit. The branch view is updated, so new queries will use the new state.
