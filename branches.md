# Branches

A branch is a series of commits, that originated in a commit of another branch (the mother-commit).

## Master
_master_ is a special branch. It is motherless and it is the default branch (the one that is used if you don't specify a branch).

## GUIDs

The binary(22) structures that you will encounter are what I call "indra-ids". They are 22-byte random alphanumeric identifiers. That means: a string of 22 random [a-zA-Z0-9] characters. Together they produce a globally unique identifier of 22^62 possibilities, which is somewhat over the standard 128 bits. 

## Database structure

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


