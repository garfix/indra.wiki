These ideas have not been worked out at the moment. They should be:

* When the table definitions change and the classes are rebuild, this should cause commits to the database. These commits contain diffs concerning table changes: AddColumn, RemoveColumn, AddIndex, RemoveIndex. These changes must be made undoable.