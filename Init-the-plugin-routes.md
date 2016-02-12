# Init the plugin routes

The first thing to do is to init the plugin routes, i.e. defines what URL are available in the plugin, their properties, and the action to perform when the url is called. As seen in the section "[Script process](../wiki#script-process)", at script init, the files `start.php` of any plugin are included to init each plugin. So that's in the file `start.php`of our plugin that we'll define the routes.

You can see, wen you created your plugin by the interface, that a sample file start.php has been created with this content : 

```php
<?php

namespace Hawk\Plugins\Stock;

App::router()->prefix('/stock', function(){
    App::router()->get(
        'stock-index',
        '',
        array(
            'action' => 'BaseController.index'
        )
    );
});
```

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

## Add a route

To add a route to your script, use the singleton App::router(). Then, there is one method for each type of HTTP request you want to expose your route (get, post, delete, patch, put). 

For example, 
```php
App::router()->get($routeId, $routePath, $params);
```

* **$routeId** is the route identifier. It must be unique for each route in the application. To be sure your route id will be unique, we advise you prefixing it by the plugin name
* **$routePath** is the route path. To define variables in your path, write /path/{myVarName}/end. When routed, the controller will be populated with this variable as a controller property (that will be accessible by $this->myVarName in the controller methods).

* **$params** are the route parameters. This array contains the following properties : 
    * **action** (mandatory) : The controller method to call for this route, formatted like this : "<controllerClass>.<method>"
    * **where** (mandatory only if the path has variables : This array defines, for each variable defined in the route path, the regular expression it has to match (without delimiters).
    * **auth** (optionnal) : Add an authorization condition for the route

if you want your route to be accessible for serveral HTTP methods, then use App::router()->any(...); 


## Prefix all routes URIs
To be sure the routes defined in your plugin don't have conflicts with other paths defined in other plugins, we advice you prefixing all the routes of your plugin by it name. To be less heavy to prefiw each route, you can use 

```php
App::router()->prefix($prefix, function(){
...
});
```

This will prefix the paths of all the routes defined under the "callback" function.

## Protect routes
To protect a route to users that can access to it, you can define the parameter "auth" for the routes you want to protect. To be less heavy to develop, you can use too : 

```php
App::router()->auth($protection, function(){
...
});
```

This will apply the protection on all the routes defined under the "callback" function. Note that you can interlock as protection level as you want : 

```php
App::router()->auth(App::session()->isLogged(), function(){
    // define here the routes that only need the user to be logged

    App::router()->auth(App::session()->isAllowed('stock.manage', function(){
        // Define here the routes that need the user to be logged AND have the permission 'stock.manage'
    });
});
``` 

Note : You could think that instead of using 
```php
App::router()->auth($protection, function(){
...
});
```

you could use 
```php
if(App::session()->isAllowed('stock.manage'){...}
```

The difference between the two methods is that if you use Router::auth, the non authorized users will be returned a 403 instead of a 404. For example, if your session expired, and you call the route 'stock-index', then a dialog box will be displayed to log you again, instead of having an error banner.