## Database tables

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

~~~
CREATE TABLE IF NOT EXISTS indra_commit_type (
    `branch_id`                 binary(22) not null,
    `type_id`	                binary(22) not null,
    `commit_index`              int not null,
    `diff`                      longtext,
    primary key (`branch_id`, `type_id`, `commit_index`)
) engine InnoDB
~~~

