To create a new branch, use this code:

~~~
$domain = new Domain();
$branch = $domain->startNewBranch();
~~~

This creates a new branch from the latest commit of the active branch. The default branch is _master_.

From here on the two branches will diverge. Commits that follow in the script will be done in the new branch.

~~~
$customerModel = new CustomerModel($domain);
$customer = $customerModel->loadCustomer($customerId);
$customer->setBirthDate('1971-09-23');
$customerModel->saveCustomer($customer);
$domain->commit('Change birth date to 1971-09-23');
~~~

To save the branch's id for later, use

~~~
$branchId = $branch->getBranchId();
~~~

To start an existing branch use either

~~~
$branch = $domain->startBranch($branch);
~~~
or
~~~
$branch = $domain->startBranchById($branchId);
~~~
