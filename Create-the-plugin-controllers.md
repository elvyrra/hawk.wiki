# Create the plugin controllers

Once you have defined the routes in your plugin, you'll need to create the corresponding controllers. Each controller is a class extending the main class \Hawk\Controller. When you created your plugin with the hawk interface, a controller snippet has been created, that display a simple 'Hello world' like page.

Now, we need to initialize our controller for the routes that we defined in the file `start.php`. For remininding, this file defines a route that goes to the stock index, and one to edit a stock element. The controller will look like : 

```php
<?php
/**
 * StockController.php
 */

namespace Hawk\Plugins\Stock;

class StockController extends Controller{

    /**
     * This method returns the list of the stock elements
     */
    public function index(){
        return 'Hello World! This plugin is ' . $this->_plugin;
    }

    /**
     * This method is used to edit and / or delete an element
     */
    public function edit(){
        return $this->elementId; // Represents the value of the variable 'elementId' defined in the route path
    }
}
```


## Start displaying a simple page

Let's start with a simple page. This example will explain how to get data from the database, generate a view, inject data in the view, use language keys, and inject javascript and CSS to your page. Each of these subjects are precised in their own section, this one is just an overview.

The lists and form will be seen later (respectively in the sections [[Forms]] and [[Lists]]).

## Get data from the database
As seen previously, Hawk is a MVC implementation, so it uses models to access the data. Nothing avoids you to make your SQl queries in the controller, but to have a clean code, it's not recommended.

A model is a class that you can define in the folder `models` and that must extend the class `\Hawk\Model`. By this extension, main part of the main used functions are already declared natively. The only things you must declare in your model class is the `$tablename` and the `$primaryColumn` :

```php
<?php

namespace Hawk\Plugins\Stock;

class StockElement extends Model{
    protected static $tablename = 'StockElement';

    protected static $primaryColumn = 'id';
}
```

Then, to get or store data from the database, you can use all the methods defined in <a href="http://hawk-app.github.io/phpdoc/class-Hawk.Model.html" target="_blank">`\Hawk\Model`</a>.

For example, let's for our first page, we'll display the last inserted element.


