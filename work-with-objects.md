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

To load the object, and change it:

~~~
$customer = $customerModel->loadCustomer($customerId);
$customer->setBirthDate('1971-09-23');
$customerModel->saveCustomer($customer);
$domain->commit('Change birth date to 1971-09-23');
~~~
