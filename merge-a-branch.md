To merge a branch (source) into another branch (target) use this code:

Let's use _master_ as the target and merge the branch _topic branch_ into it.

~~~
$master = $domain->getMasterBranch();
$topicBranch = $domain->getBranchById($branchId);
$domain->mergeBranch($topicBranch, "Merge topic branch into master");
~~~