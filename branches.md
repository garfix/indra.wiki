A branch is a chain of commits. Only the pointer to the last commit (head) is stored. 

A branch has a "branch view" for each object type. This is just a flat table that stores all objects of an object type. It allows you to query objects from a branch with SQL, as you would in a normal database.

## Master
_master_ is a special branch. It is the default branch (the one that is used if you don't specify a branch).

## GUIDs

The binary(22) structures that you will encounter are what I call "indra-ids". They are 22-byte random alphanumeric identifiers. That means: a string of 22 random [a-zA-Z0-9] characters. Together they produce a globally unique identifier of 22^62 possibilities, which is somewhat over the standard 128 bits (that is commonly used to generate unique identifiers).

## Table structure

Here is the creation statement:

~~~
CREATE TABLE IF NOT EXISTS indra_branch (
    `branch_id`                 binary(22) not null,
    `branch_name`               varchar(255),
    `head_commit_id`            binary(22) not null
    primary key (`branch_id`)
) engine InnoDB
~~~

_branch_id_ is simply the identifier of the branch.

_head_commit_id_ is the id of the _last_ commit in this branch.
