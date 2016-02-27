# Develop plugins in a Hawk system

Hawk is a modular system, it means that every feature you want to add in your application must be embed in a plugin. There are two types of plugins : 
* The main plugins (main, install, admin), that ensure the system to work at start, that you should not modify
* The feature plugins, that you develop under the folder "plugins"

This wiki will explain how to create your own plugin, install it, add the menu items to access it, and how to protect it with user permissions. It is written around an example of a plugin that manage a simple stock.

***
## Create a new plugin
A new plugin is a folder in the main folder `plugins`, where you define the features you want to add. To create your plugin, Hawk integrates a form that will create the plugin structure. Go on your application, in the plugins manager :
(img menu-plugins.png)

Then click on the button "Create a plugin", fill the form that appears, and valid (for our example, the plugin name wille be "stock"). The structure of the plugin is created.

Now, you can see in the folder "plugins" that a folder with the name you filled appears. Let's see the structure of your plugin.

## Plugin structure
The plugin folder contains the followin elements :

> * **classes** : This folder can contains utility classes you could need to develop for your plugin. Basically, a class is also integrated to this folder : Installer. This file **must never be removed**, because the class inside defines the actions to perform for your plugin on installation, activation, uninstallation and deactivation. Usually, installation will create the tables your plugin needs to work, activation will create the menu items to access it, and permissions to protect it, and deactivation and uninstallation do the opposite operations.

> * **controllers** : This folder contains the controllers of the plugin, i.e the classes and methods the plugins URIs are routed on. Controllers get the data to display and/or treat by the models, inject them in the views, and return the result to expose to the client.

> * **lang** : This folder contains the language keys for the plugin. Each language file must have a basename with the format : <plugin>.<lang>.lang. Then, inside the file, each line will be formatted as : <keyname> = "translation in the file language"

> * **models** : This folder contains the models of the plugin, i.e the classes that access directly to the database data. Each class in this folder must inherit the class ``Model``, to embed all the methods already defined in this parent class.

> * **static** : This folder contains the static files of the plugin. It usually contains two subfolders : js and less, each one containing respectively the JS files and the LESS files (Hawk uses LESS for styling plugins). To access them by the client, these files must be copied into the main folder ``/static/plugins/{pluginName}``, because only the file ``index.php`` and the folder ``static`` are accessible through a HTTP request. Methods exists in main class Plugin to copy these files and get their URL.

> * **views** : This folder contains the views of the plugin. Views are HTML templates, where controllers inject data to be displayed. The class View allows to parse views, inject data inside and return the HTML result.

> * **widgets** : Widgets are mini controllers that you can include in a view. It can be for instance a search form, or a list filter, your include in a page sidebar

> * **manifest.json** : This file is not used during script execution. It simply contains the definition of your plugin, but it is required, and must contain a valid JSON object.

> * **start.php** : This file is the init script of your plugin. That's inside this file you define the routes of the plugins (i.e the URIs for the pages of the plugin, and the controller they matches), the PHP events you could want to listen to link your plugin with another one, the permissions to access your routes, ... etc
