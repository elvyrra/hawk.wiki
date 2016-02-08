# Initialize the plugin installer

As we saw in the chapter about a plugin structure, when you create a new plugin, a class `Installer` is created. this class must be defined (else the plugin instanciation will throw an exception) and extends the abstract class `\Hawk\PluginInstaller`.

## Methods to define
Four methods must be defined because they are abstract in `\Hawk\PluginInstaller` :
* **install()** : This method will be executed after the default installation that add the plugin in the database. Usually, this method will create the tables the plugin needs to work. If no specific action is expected for your plugin installation, just define the method prototype.

* **uninstall()** : This method is executed after the plugin has been removed from the database. Usually, it drops the tables that have been created in the method `install`.

* **activate()** : This method is executed after the flag 'active' has been passed to 1 in the database. Usually, in this method, you will create the menu items to access your plugin pages, and the permissions to protect it routes.

