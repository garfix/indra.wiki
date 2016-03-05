## The database

Create a MySQL database for your application, or use an existing database. Make sure you have set up a default character set present. Indra does not presume any.

Tell Indra about your MySqli connection. This may be the default connection of your request.

~~~
$mysqli = new mysqli('<hostname>', '<username>', '<password>', '<database-name>');

Context::setMySqli($mysqli);
~~~

Currently MySqli is the only database library supported.

## Create necessary tables

Execute this code once. Place it in an initialisation script.

~~~
$tableCreator = new TableCreator();
$tableCreator->createBasicTables();
~~~

## Context

The library has one class that keeps track of all dependencies you may want to customize in your application.

Before using any part of the library in your script, set up this context. It needs to be done once per script, at the start.

The name of the active user is used as part of the commit. It can be used to track who has made what changes. To set the name of the current user, create a custom class and assign an instance to the Context

~~~
class MyUserNameProvider extends UserNameProvider
{
    public function getUserName()
    {
        #todo: replace this with your means to get the name of the active user
        return $this->getActiveUser()->getName();
    }
}

Context::setUserNameProvider(new MyUserNameProvider());
~~~

To have Indra use your existing database connection, use:

~~~
Context::setMySqli($db);
~~~

$db must be either mysqli, or a custom subclass of it.

You can use this to make Indra use the same database connection that you use in the rest of your application.

Context provides some other ways to change "dependencies". These are only interesting for testing or extending the library.