Once you have created an object type, this is how you handle objects.

First instantiate the model of your type (here: Customer)

~~~
$domain = new Domain();
$customerModel = new CustomerModel($domain);
~~~

Create an instance of the type and save it

~~~
$customer = $customerModel->createCustomer();
$customer->setName('Dr. Jones');
$customerModel->saveCustomer($customer);
~~~

This will not actually write the object to the database. To do that, use:

~~~
$domain->commit('Add customer Dr. Jones');
~~~

Except for adding this commit to the active branch (which is _master_, by default), this also updates the branch view. 

This brings us to querying objects. Objects are stored in regular database tables. These tables are generated and have UUIDs for identifiers. In order to deal with them in code, some constants and methods were generated to access these names in a human-readable way. Here's a simple example of 

~~~
$query = "SELECT " . CustomerTable::NAME . " FROM " . $model->getCustomerTable();
~~~

You can execute query this query by using the database connection found in Context.

~~~
$rows = Context::getDB()->queryMultipleRows();
~~~

But you may also use your own database connection.


To load the object, and change it:

~~~
$customer = $customerModel->loadCustomer($customerId);
$customer->setBirthDate('1971-09-23');
$customerModel->saveCustomer($customer);
$domain->commit('Change birth date to 1971-09-23');
~~~

It may be useful to save and/or remove multiple objects and commit them in a single commit. This way, it is easier to track and undo changes.
