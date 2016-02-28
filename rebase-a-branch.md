Let me first explain what "rebase" means. You may know it from Git. It allows you to change or update the base of your commits in a branch. When you are have a main branch and a working branch, it can be useful to base your working changes on the current state of the main branch, in stead of the old state at the time of the branch. This is what rebase allows you to do.

It is best pictured in these three steps:

* Take the commits you have made in your branch apart
* Find the last commit of the (new) branch
* Add the commit you took apart and add them to the (new) branch

In code:

~~~
// move to a topic branch
$domain->checkoutBranch($topicBranch);

// rebase topic branch on top of master
// this only changes the topic branch; master is unaffected
$domain->rebaseBranch($domain->getMasterBranch());
~~~

Internally, these steps are performed. Suppose we rebase _target_ on top of _source_.

* The commits that were added to _target_ since it left _source_ are collected
* The first one of these commits changes its _mother_commit_id_ to the head commit of _source_
* The branch views of _target_ are removed and replaced by the branch views of _source_. This may mean that some old views (tables) are removed. The views are copied in a shallow way. Complete tables are not copied, just references to them.
* All the diffs of the collected commits are performed on the new branch views of _target_

Note that the branch itself, in the technical sense as a pointer to a commit, has not changed at all. Only the internal structure of its chain of commits has changed.
