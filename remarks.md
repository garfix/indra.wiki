Some remarks that may be of use

* When using this library, keep your tables small. They have to copied around, which takes time, and need to be stored, which takes space. So small tables makes working with the library much more of a pleasure.
* The "Context" class is an example of the "Ambient context" dependency injection design pattern. It keeps track o f all dependencies with the outside world.
* This library creates, alters and deletes tables. These tables cause MySQL transactions to commit prematurely. This is important to know while testing, but also when the library is embedded in application code that uses transactions.
* It seems possible, in principle, to link two Indra databases, and push a branch in one database to another database. It's just an idea ;)
