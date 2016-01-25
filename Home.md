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


# Autoload
