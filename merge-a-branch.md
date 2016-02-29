To merge a branch (source) into another branch (target) use this code:

Let's merge the branch _topic branch_ into the branch _some branch_.

At the start of a request, the default active branch is _master_. If you want to merge the branch into a different branch than master, first change the active branch:

~~~
$someBranch = $domain->getBranchById($someBranchId);
$domain->startBranch($someBranch);
~~~

Now $someBranch is the active branch. Then merge $topicBranch into it:

~~~
$topicBranch = $domain->getBranchById($branchId);
$domain->mergeBranch($topicBranch, "Merge topic branch into master");
~~~

Internally, the library goes through these steps:

* it searches for the commit that forms the forking point between the two branches.
* all commits from this point up to the head of _topic branch_ are then collected and grouped into a single new commit.
* this new commit is then added to _some branch_

This is different from the way Git works, for example. I choose for this option to keep the branches simpler. The main difference lies in the fact that Git keeps two parents for a merge commit. This library keeps only one. 

I am presuming that the separate commits of the topic branch are not relevant to keep around. Further, this scheme allows me to actually remove the commits of the topic branch completely, in an almost trivial way.
