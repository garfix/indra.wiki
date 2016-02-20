To create a new object type, provide a "picket class", and type definition. Then ask Indra to generate the classes for you.

In the following example we will create the class for the Product type.

First you'll need to provide an empty class that Indra will use to create its classes. As this class serves as a picket for the new building of classes, we call it a picket class.

~~~
<?php

namespace my_module\product;

class ProductPicket
{
}
~~~

Then we define our type (Product) and ask the class creator to create the type classes in the same directory as where ProductPicket is located.

~~~
$classCreator = new ClassCreator();

$typeDefinition = new TypeDefinition();
$typeDefinition->addAttribute('name')->setDataTypeVarchar();
$typeDefinition->addAttribute('introductionDate')->setDataTypeDate();
$classCreator->createClasses(ProductPicket::class, $typeDefinition);
~~~