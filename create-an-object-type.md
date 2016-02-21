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

When you run this code, you will find that Indra has created the following classes. I leave out much of the code for brevity:

~~~
<?php

namespace my_module\product;

use indra\object\DomainObject;

/**
 * This class was auto-generated. Do not change it, for it will be overwritten.
 */
class Product extends DomainObject
{
    /**
     * @return $this
     */
    public function setName($attribute)
    {
        $this->attributes['DicYD5wDu5eCDNYOONP0j9'] = $attribute;
    }

    /**
     * @return mixed
     */
    public function getName()
    {
        return isset($this->attributes['DicYD5wDu5eCDNYOONP0j9']) ? $this->attributes['DicYD5wDu5eCDNYOONP0j9'] : null;
    }
...
}

class ProductModel extends Model
{
    /**
     * @return Product
     */
    public function createProduct()
    {
        $type = $this->getType();
        $object = new Product($type, Context::getIdGenerator()->generateId(), []);
        return $object;
    }

    public function saveProduct(Product $object)
    {
        $this->domain->addToSaveList($object);
    }
...
}

class ProductTable extends TableView
{
    const NAME = 'gkRsxy89gdgjohqq7e5m2z';
    const INTRODUCTIONDATE = 'mJw5Z7Y3eLiL1GL02dKYrY';
    const PRICE = 'DgwRVdPt34TapFWPgXWl0Y';

}

class ProductType extends Type
{
    public function __construct()
    {
        $this->attributes['DicYD5wDu5eCDNYOONP0j9'] = new Attribute('DicYD5wDu5eCDNYOONP0j9', 'name');
        $this->attributes['gRod23olFohIwbVObGuxco'] = new Attribute('gRod23olFohIwbVObGuxco', 'introductionDate');
        $this->attributes['DgwRVdPt34TapFWPgXWl0Y'] = new Attribute('DgwRVdPt34TapFWPgXWl0Y', 'price');

    }

    /**
     * @return string Indra id.
     */
    public function getId()
    {
        return '7qy1iwGBZbpTAu657Oywqz';
    }
}
~~~

Note the warning: these classes are generated, and will be overwritten when "createClasses" is run again. So don't add any of your own code to it. It will be overwritten. 

When the classes are overwritten, the UUIDs will be preserved, since they are links to structures in the database.

As you can see here, both the object id and the attributes are 22-byte random identifiers (UUIDs). The attribute name "introductionName" is just syntactic sugar for the PHP code. In the database, the attribute is stored as "gRod23olFohIwbVObGuxco". The advantage is that a change of name does not influence the database.

The advantage of UUIDs in stead of auto-incremented integers for object-ids is that they can be easily generated in different branches and then merged.

What are these classes for? In short

* Product: use this class to get / set attributes
* ProductModel: use this class to load / save / remove objects
* ProductTable: it contains the attribute names used in SQL queries
* ProductType: it contains the type definition. you don't need it directly
