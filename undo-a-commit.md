Given a branch-id and commit index (the location of a commit in a branch), undo a commit with

~~~
$commit = $domain->getCommitById($branchId, $commitIndex);
$domain->revertCommit($commit);
~~~

This creates a new commit (a "merge commit") in the active branch. This commit reverses the changes made in $commit. The branch view is updated, so new queries will use the new state.

## Undo a merge commit

A merge commit has a _father_commit_id_ to anchor it to the head of the branch that was merged. Next to that it contains a number of type-specific diffs, that each hold references to the commits of the merged branch. By giving  the merge commit type-specific diffs, it can be reverted just like any other commit. It means that the code does not need to make an exception for merge commits.
