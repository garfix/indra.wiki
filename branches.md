A branch is a series of commits, that originates in a commit of another branch (the mother-commit).

## Master
_master_ is a special branch. It is motherless and it is the default branch (the one that is used if you don't specify a branch).

## GUIDs

The binary(22) structures that you will encounter are what I call "indra-ids". They are 22-byte random alphanumeric identifiers. That means: a string of 22 random [a-zA-Z0-9] characters. Together they produce a globally unique identifier of 22^62 possibilities, which is somewhat over the standard 128 bits (that is commonly used to generate unique identifiers).

## Table structure

Here is the creation statement:

~~~
CREATE TABLE IF NOT EXISTS indra_branch (
    `branch_id`                 binary(22) not null,
    `commit_index`              int not null,
    `mother_branch_id`	        binary(22),
    `mother_commit_index`       int,
    primary key (`branch_id`)
) engine InnoDB
~~~

_branch_id_ is simply the identifier of the branch.

_commit_index_ is the index of the _last_ commit in this branch.

The combination of _mother_branch_id_ / _mother_commit_index_ identifies the commit in another branch. It is the commit that immediately preceded this branch.

## Mother commit

It is well-possible to treat a branch as simply a pointer to its last commit. _Git_ does this, for example. Each commit then has a pointer to the previous commit. It is a linked list structure.

This technique would be simpler to implement and I wanted to use it. However, they are not handy for many database queries. To query a series of commits in-order all commits would need to be loaded and ordered in PHP, before they could be used. For this reason of speed, I choose the one-mother-per-branch approach.

Combinations of the two approaches are thinkable, of course.
