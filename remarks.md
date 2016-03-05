## Some remarks that may be of use

* When using this library, keep your tables small. They have to copied around, which takes time, and need to be stored, which takes space. So small tables makes working with the library much more of a pleasure.
* The "Context" class is an example of the "Ambient context" dependency injection design pattern. It keeps track o f all dependencies with the outside world.
* This library creates, alters and deletes tables. These tables cause MySQL transactions to commit prematurely. This is important to know while testing, but also when the library is embedded in application code that uses transactions.
* It seems possible, in principle, to link two Indra databases, and push a branch in one database to another database. It's just an idea ;)
* All Domain methods presume there is an active branch (and commit) upon which these methods are performed. So there is an implicit parameter to all these methods. The only exception is "removeBranch" which acts on a different branch. This was done to prevent you from sawing off the branch that you sit on :) This would would make the active branch a deleted branch and this is undesirable, of course.

## Comparing Indra to other version control systems

* Is Indra a sort of Git for data? No, not really. An attempt was made to resemble Git's conceptual model. Indra's command names have been derived from Git. The commit and branch structures resemble Git.
* But Indra does not copy the lower level implementations of Git. Indra has nothing of the trees that Git uses. In Git, each commit is a complete state of the repository. In storing diffs, Indra is much more like SVN. One has to choose the implementation that best suits the domain. A relational database does not have the tree structure that a file system does. Database size is also more precious than file system size.
* Indra is not distributed, like Git. It does not have push/fetch commands.
