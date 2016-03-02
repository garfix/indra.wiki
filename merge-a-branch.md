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
* all commits from this point up to the head of _topic branch_ are run on the active branch.
* a new commit is added to the active branch, that keeps track of the head of the _topic branch_ as its "father commit"

When a topic branch was merged before, it will be merged only from the point it left off last time. This is the point that was marked as the father commit.

