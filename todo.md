These ideas have not been worked out at the moment. They should be:

* When the table definitions change and the classes are rebuild, this should cause commits to the database. These commits contain diffs concerning table changes: AddColumn, RemoveColumn, AddIndex, RemoveIndex. These changes must be made undoable.

I don't have any plans to work on this project. It is a proof-of-concept. To make it ready for production, it needs a lot of work. If you are interested in this, fork the project, or extend it, and, if it is of reasonable quality, I will merge it. :)
