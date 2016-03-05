These ideas have not been worked out at the moment. They should be:

* When the table definitions change and the classes are rebuild, this should cause commits to the database. These commits contain diffs concerning table changes: AddColumn, RemoveColumn, AddIndex, RemoveIndex. These changes must be made undoable.
* It is not okay to just undo _any_ commit. Other commits depend on it. There should be a system that checks if a given undo is allowed, given its successive dependent commits.
* It should be possible to define indexes on the type and to create and copy them on the database tables.
* Commits should be atomic. Loading attributes, creating the commit, and adding the diffs per type, should not be interruptable by another thread or request, for this causes data corruption.

This project is a proof-of-concept. To make it ready for production, it needs a lot of work. If you are interested in this, fork the project, or extend it, and, if it is of reasonable quality, I will merge it.

You are free to contact me about this project. I would be happy to speak to a kindred soul :)
