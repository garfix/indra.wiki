## Database tables

A commit is stored as a record in _indra_commit_. Its branch and index in the branch are stored, along with the date/time, the reason for the commit, the name of the user making the commit, and a descriptive reason.

~~~
CREATE TABLE IF NOT EXISTS indra_commit (
    `branch_id`                 binary(22) not null,
    `commit_index`              int not null,
    `reason`	                varchar(255),
    `username`	                varchar(255),
    `datetime`                  datetime,
    `merge_branch_id`           binary(22) default null,
    `merge_commit_index`        int default null,
    primary key (`branch_id`, `commit_index`)
) engine InnoDB
~~~

The changes made in the commit are collected per object type. This allows for querying for all commits of a given object type.

~~~
CREATE TABLE IF NOT EXISTS indra_commit_type (
    `branch_id`                 binary(22) not null,
    `type_id`	                binary(22) not null,
    `commit_index`              int not null,
    `diff`                      longtext,
    primary key (`branch_id`, `type_id`, `commit_index`)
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

