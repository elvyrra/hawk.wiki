# Init the plugin routes

The first thing to do is to init the plugin routes, i.e. defines what URL are available in the plugin, their properties, and the action to perform when the url is called. As seen in the section "[Script process](../wiki#script-process)", at script init, the files `start.php` of any plugin are included to init each plugin. So that's in the file `start.php`of our plugin that we'll define the routes.

For our example of a stock plugin, we need : 
* A route that display the list of our stock elements
* A route to edit an element (we can have the same route to display and / treat the edit form)
* Prevent non authorized people to access these routes

```php
<?php

namespace Hawk\Plugins\Stock;

/**
 * Prefix all the plugin routes URL with '/stock'
 */
App::router()->prefix('/stock', function(){

    /**
     * prevent non authorized users to access the plugin routes
     */
    App::router()->auth(App::session()->isAllowed('stock.manage'), function(){

        /**
         * Define the route to display the list of the stock elements
         */
        App::router()->get('stock-index', '/', array(
            // define the ControllerClass.method the route performs
            'action' => 'StockController.index'
        ));

        /**
         * Define the route to edit an element
         */
        App::router()->any('stock-edit-element', '/{elementId}', array(
            // Define the path variables patterns
            'where' => array(
                'elementId' => '\d+',
            ),
            'action' => 'StockController.edit'
        ));
    });
});
```

Note : You could think that instead of using 
```php
App::router()->auth(App::session()->isAllowed('stock.manage'), function(){...});
``` 

you could use 
```php
if(App::session()->isAllowed('stock.manage'){...}
```

The difference between the two methods is that if you use Router::auth, the non authorized users will be returned a 403 instead of a 404. For example, if your session expired, and you call the route 'stock-index', then a dialog box will be displayed to log you again, instead of having an error banner.