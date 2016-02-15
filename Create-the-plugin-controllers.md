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

IMPORTANT : Do not "echo" your result in the controllers methods, but return it. This is important for hawk process, because the data you return will be sent in an event after the controller execution. This event can be listen to modify the result before be sent in the body of the HTTP response. This can be useful if you're developing a plugin that add features on existing plugins.



