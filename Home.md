# Hawk : Developer guide

Hawk is a web application, developped to allow lambda users to create their own web app without any skill in programming. But Hawk has another goal : to simplify developpers life to create their specific application, or to develop plugins to expose the the community.

This document is dedicated to web developers, that want to learn how to create their application, with two main axes : 
* How to develop a plugin
* How to develop a theme


***

## Hawk structure

First of all, let's see how is made Hawk, and how a page is generated with this engine. The following list displays the main folders of Hawk, what they contains.

* **cache** : 

* **custom-lib** : 

* **etc** : 

* **includes** : 
    * **autoload.php** : 
    * **config.php** : 
    * **constants.php** : 
    * **custom-constants.php** : 
    * **error-handler.php** : 

* **lib** : 

* **logs** : 

* **main-plugins** : 

* **plugins** : 

* **static** : 

* **themes** : 

* **tmp** : 

* **userfiles** : 


## Script process 

This paragraph explains how a HTTP request is treated by Hawk. Read this, it could respond to questions you could have later.

1. First thing to know, only the file `index.php` and the folder `static` are accessible through a HTTP request
2. All requests on a non static file are redirected to `index.php`
3. The file `includes/constants.php` is included, to define the main constants of Hawk
4. The file `includes/custom-constants.php is included
5. The file `includes/autoload.php` is included, what defines the autoload rules (c.f [Autoload section](#autoload))
6. The application singletons are initialized (session, errorHandler, router, request, response, ...)
7. The file `includes/config.php` is included, which defines the application configuration
8. The session is started.
9. The language is detected, depending on the configuration, and the (logged) user's one.
10. For all the active plugins, their file `start.php` is included, which defines all the possible routes of the application and declare event listeners.
11. The routage is computed with the current URI.
12. The controller method corresponding to the route is executed.
13. The result is injected into the response body.
14. The response is sent to the client.


## Autoload

Autoload is one on the many axes we workes to make it simply. Their are few rules to generate your classes to make them available to autoload :

* The file containing your class must be names `<classname>.php`
* The classes in a plugin must declare the namespace `Hawk\Plugin\<pluginNamespace>` where **pluginNamespace** is the name of your plugin folder, replacing any first word character by a capital letter, and removing all other characters. For instance, if you want to create the class MyClass in the plugin my-plugin, the file will contain :

```php
<?php
// MyClass.php

namespace Hawk\Plugins\MyPlugin;

class MyClass {

}
```

* The classes placed in `custom-lib` must not have namespace, or have the namespace `Hawk`
* The classes defining a view plugin must be placed in `custom-lib`, with the namespace `Hawk\View`Plugins`


### Classes aliases
To simplify development, an alias system has been developed, to inject Hawk core classes in every plugins. This is very useful, because in your plugin classes, you don't have to specify `Hawk\<class>` any time you want to use them. For exemple, if you define a class `MyController` inheriting \Hawk\Controller class in your plugin `my-plugin`, you'll write : 

```php
<?php
//MyController.php

namespace Hawk\Plugins\MyPlugin;

class MyController extends Controller{ // extends \Hawk\Controller
    public function index(){
        return Lang::get('my-plugin.my-key'); // use \Hawk\Lang class
    }
}
```

### Autoload cache
To optimize performances, a cache system has been developed to allow the script not to search classes files at each script execution. This file is created in `cache/autoload-cache.php`. Each time autoload is called for a new class, the found file is registered in the cache, and will be read from it the next execution.