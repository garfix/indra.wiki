A snapshot is a structure like the branch view. It defines a view-id for objects of some type for a single commit.

This is the table

~~~
CREATE TABLE IF NOT EXISTS indra_snapshot (
    `commit_id`			binary(22) not null,
    `type_id`			binary(22) not null,
    `view_id`	                binary(22) not null,
    primary key (`branch_id`, `type_id`)
) engine InnoDB
~~~

A snapshot is created only for a commit-checkout. It is a temporary structure that provides a object-type table reflecting a single commit in the past. Snapshot view_ids are not shared, as branch view_ids are.

Snapshots should be removed once a day, to keep the database small.
