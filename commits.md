## Database tables

A commit is stored as a record in _indra_commit_. Its id is stored, along with the date/time, the reason for the commit, the name of the user making the commit, and a descriptive reason.

~~~
CREATE TABLE IF NOT EXISTS indra_commit (
    `commit_id`                 binary(22) not null,
    `mother_commit_id`          binary(22),
    `father_commit_id`          binary(22),
    `reason`	                varchar(255),
    `username`	                varchar(255),
    `datetime`                  datetime,
    primary key (`commit_id`)
) engine InnoDB
~~~

_mother_commit_id_ is a pointer to the previous commit. A branch is then simply a linked list of commits. The first commit of master has mother commit of null, the others all have a mother commit.

_father_commit_id_ is a pointer to the branch that was merged. Commits that have a father commit are called merge commits. They are relatively rare.

The changes made in the commit are collected per object type. This allows for querying for all commits of just a single object type.

~~~
CREATE TABLE IF NOT EXISTS indra_commit_type (
    `commit_id`                 binary(22) not null,
    `type_id`	                binary(22) not null,
    `diff`                      longtext,
    primary key (`branch_id`, `type_id`)
) engine InnoDB
~~~

_type_id_ is the identifier of the object type (i.e. Customer).

_diff_ holds a serialized representation of all changes in objects of the given object type. Such a diff (in unserialized form, for readability) may look like this

~~~
[
    [
        'class' => 'AttributeValuesChanged',
        'object' => 'dGEMYag41JDCmJPcmsHxau',
        'attributes' => [
            'pAHqZrwtteT4gGIvMHF3XH' => ['Dr. Jones', 'Dr. Who']
        ]
    ]
]
~~~

This diff holds a single change: an object's attribute (name) changed from 'Dr. Jones' to 'Dr. Who'. Both the new value of the change and the old value of the change are stored. The old value is only used to undo a commit.

