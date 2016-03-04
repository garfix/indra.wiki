To show a history of the commits of a branch, first get the head commit id of the branch.

~~~
$branch = $domain->getBranchById($branchId);
$commitId = $branch->getHeadCommitId();
~~~

You can show this commit, and a number of its mother commits, by calling

~~~
$commits = $domain->getCommitList($commitId, 50);

foreach ($commits as $commit) {
    echo $commit->getReason() . ", " . $commit->getUserName() . ", " . $commit->getDateTime()->format('d-m-Y H:i:s');
}
~~~

If you take the mother_commit_id of the last commit, you can list the next page of 50 commits.

~~~
$commitId = $commits[count($commits) - 1]->getMotherCommitId();
~~~
