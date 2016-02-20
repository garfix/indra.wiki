To merge a branch (source) into another branch (target) use this code:

Let's use merge the branch _topic branch_ into the active branch.

The active branch is _master_. If you want to merge the branch into a different branch than master, first change the active branch:

~~~
$someBranch = $domain->getBranchById($someBranchId);
$domain->startBranch($someBranch);
~~~

Now $someBranch is the active branch. Then merge $topicBranch into it:

~~~
$topicBranch = $domain->getBranchById($branchId);
$domain->mergeBranch($topicBranch, "Merge topic branch into master");
~~~