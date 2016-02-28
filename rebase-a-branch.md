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
