# Manage database data

In this section, we'll see how to retreive data from the database, and register data. Two methods are available to access the database from a controller : 

## 1. Use the class <a href="http://hawk-app.github.io/phpdoc/class-Hawk.DB.html" target="_blank">DB</a> (not recommended)
Hawk provides a class DB, that is used to access the database. an instance is created when the script starts, and is accessible through the singleton `App::db()`.

To see all the available methods of the class DB, please refer to the <a href="http://hawk-app.github.io/phpdoc/class-Hawk.DB.html" target="_blank">PHPDoc</a>

## 2. Use the models (recommended)
Hawk provides a class <a href="http://hawk-app.github.io/phpdoc/class-Hawk.Model.html" target="_blank">`Model`</a>, that uses the class DB, and already wraps SQL queries. This class provides many methods to get a list of objects or a single object from the database, save and delete data.

### How to use the class Model
To be used, the class Model must be extended by another class that will be called. The class extending Model must be define at least the `static property $tablename = 'tablename'`, and can also define the `$primaryColumn` (default "id") and the `$dbname` (default `MAINDB`, which matches the name of the configured DB instance for the application).

Let's see an example to access the table 'StockElement' we created in the installer of our example plugin : 
```php
<?php

namespace Hawk\Plugins\Stock;

class StockElement extends Model{
    protected static $tablename = 'StockElement';

    protected static $primaryColumn = 'id';
}
```

Now your model is created, you can use it to read, write and delete data in the table 'StockElement'. Let's see the most used methods in the class Model (To have more details, please refer to the <a href="http://hawk-app.github.io/phpdoc/class-Hawk.Model.html" target="_blank">PHP Doc</a>).

```php
/**
 * Get all the registers in the table StockElement, and index them by their id
 */
$elements = StockElement::getAll('id');

/**
 * Get one element by it id
 */
$element = StockElement::getById($id);

/**
 * Get the element named 'element-name' (StockElement::getBySQL exists too)
 */
$element = StockElement::getByExample(
    new DBExample(array(
        'name' => 'element-name'
    ))
));

/**
 * Insert a new element
 */
$element = new StockElement(array(
    'name' => 'my Name',
    'quantity' => 100
));
$element->save();

/**
 * Update an existing element
 */
$element->set('name' => 'Change my name');
$element->save();


/**
 * Delete an element
 */
StockElement::getById($id)->delete();
```

### DBExamples
You can see in the previous example that we used a class named [DBExample](http://hawk-app.github.io/phpdoc/class-Hawk.DBExample.html). DBExample is a class that has been created to simplify SQL expressions, and ensure no SQL injection are possible.

The idea of this class is that you define your 'WHERE' SQL expression as an structured array. The syntax is near the one used for `MongoDB` queries. Then, when your example is parsed by the class DB or Model, it is parsed to a prepared statement and binded values are automatically created. I think that some examples could be more fine. Let's start with the instruction to get the element named 'element-name' : 

```php
/**
 * Get the element names 'element-name' with SQL
 */
$element = StockElement::getBySQL(
    'name = :name',
    array(
        'name' => 'element-name'
    )
);

/**
 * Get the element named 'element-name' with DBExample
 */
$element = StockElement::getByExample(
    new DBExample(array(
        'name' => 'element-name'
    ))
));

```

Let's see other examples :
```php
/**
 * Equality
 * SQL Expression : color = 'red'
 */
$where = new DBExample(array(
    'color' => 'red'
)):

/**
 * Not equal
 * SQL Expression : color <> 'red'
 */
$where = new DBExample(array(
    'color' => array(
        '$ne' => 'red'
    )
));

/**
 * Lower than
 * SQL Expression : number < 12
 */
$where = new DBExample(array(
    'number' => array(
        '$lt' => 12
    )
));

/**
 * Lower or equal than
 * SQL Expression : number <= 12
 */
$where = new DBExample(array(
    'number' => array(
        '$lte' => 12
    )
));

/**
 * Greater than
 * SQL Expression : number > 12
 */
$where = new DBExample(array(
    'number' => array(
        '$gt' => 12
    )
));

/**
 * Greater or equal than
 * SQL Expression : number >= 12
 */
$where = new DBExample(array(
    'number' => array(
        '$gte' => 12
    )
));

/**
 * Like 
 * SQl Expression : firstname LIKE 'Gar%'
 */
$where = new DBExample(array(
    'firstname' => array(
        '$like' => 'Gar%'
    )
));

/**
 * Not like 
 * SQl Expression : firstname NOT LIKE 'Gar%'
 */
$where = new DBExample(array(
    'firstname' => array(
        '$nlike' => 'Gar%'
    )
));


/**
 * IN
 * SQl Expression : firstname IN ('Mike', 'Alex', 'Garry')
 */
$where = new DBExample(array(
    'firstname' => array(
        '$in' => array('Mike', 'Alex', 'Garry')
    ) 
));

/**
 * NOT IN
 * SQl Expression : firstname NOT IN ('Mike', 'Alex', 'Garry')
 */
$where = new DBExample(array(
    'firstname' => array(
        '$nin' => array('Mike', 'Alex', 'Garry')
    ) 
));


/**
 * NULL
 * SQl Expression : birthday IS NULL
 */
$where = new DBExample(array(
    'birthday' => '$null'
));


/**
 * NOT NULL
 * SQl Expression : birthday IS NOT NULL
 */
$where = new DBExample(array(
    'birthday' => '$notnull'
));


/**
 * AND / OR
 * SQL Expression : (firstname='Mike' AND lastname='Tyson') OR companyName IS NOT NULL
 */
$where = new DBExample(array(
    '$or' => array(
        array(
            'firstname' => 'Mike',
            'lastname' => 'Tyson'
        ),
        array(
            'companyName' => '$notnull'
        )
    )
));
```

The class DBExample can be used in Models as wee saw, and can be used in the class DB : 
```php
$example = new DBExample(array(
    'id' => 1
));
$users = App::db()->select(array(
    'from' => 'User',
    'where' => $where
));
```