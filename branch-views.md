A branch view points is a structure that defines a view-id for objects of some type in a branch.

This is the table

~~~
CREATE TABLE IF NOT EXISTS indra_branch_view (
    `branch_id`			binary(22) not null,
    `type_id`			binary(22) not null,
    `view_id`	                binary(22) not null,
    primary key (`branch_id`, `type_id`)
) engine InnoDB
~~~

The idea is best made clear with an example. Branch A has branch views for each of its object types (type_id) Customer, Product, Document. For each of these object types it holds a view_id. This view_id, preceded with the prefix 'view_' forms the actual simple database table for the type. This view-table is just a traditional relational database table with a column for each attribute of the object type.

When a new branch is created, the new branch copies the branch view records from its mother commit. Only the branch_id changes. Both branches now use the same view-table. This functions as a lazy copy of the entire database into the new branch.

Only when the new branch makes a change into one of the objects, will a complete copy of the view-table of this type be created. And the view_id of the branch view will be updated.

This solution makes branching fast and working within a branch is just as fast as working in a traditional database. Each branch creates a full table for each object type it actually works with. While this a relatively small price, compared to copying the full database in each branch, it is a price nonetheless, and care should be  taken to keep the number of branches low.
