# Initialize the plugin installer

As we saw in the chapter about a plugin structure, when you create a new plugin, a class `Installer` is created. this class must be defined (else the plugin instanciation will throw an exception) and extends the abstract class `\Hawk\PluginInstaller`.

To be used, a plugin needs to be installed and activated. These two steps are important to let the application administrator to install the plugin, then manage it settings, and finally activate it to be visible to the users.

## Methods to define
Four methods must be defined because they are abstract in `\Hawk\PluginInstaller` :

* **install()** : This method will be executed after the default installation that add the plugin in the database. Usually, this method will create the tables the plugin needs to work. If no specific action is expected for your plugin installation, just define the method prototype.

* **uninstall()** : This method is executed after the plugin has been removed from the database. Usually, it drops the tables that have been created in the method `install`.

* **activate()** : This method is executed after the flag 'active' has been passed to 1 in the database. Usually, in this method, you will create the menu items to access your plugin pages, and the permissions to protect it routes. Your plugin will not be accessible while the application administrator did not activate the plugin. 

* **deactivate()** : This method is executed after the flag 'active' has been passed to 0 in the database. Usually, it removes the permissions and menu items that have been created in the method `activate`.

# settings
Another method, `settings()`, is defaultly commented in the pluign installer. This method is not required. It must be defined when you want the administrator can modify plugin preferences. In this method, you will usually generate a form that will be displayed to the user when he clicks on the button "settings" on the plugins management page. The best practice for this method is to generate a form, then if it is submitted (`$form->submitted()`), you will register the form value in the table Option of your database, else, you will display the form (`return $form->display();`).

# Updates
Other methods can be defined in your plugin in each release you push in production. For instance, if you pushed a new version v1.5.2, you can implement the method `public function v1_5_2()`. The actions implemented in this method will be executed when the plugin is updated to this version. These methods usually are implemented when you have database modifications between two versions, and needs to apply them when the user updates the plugin. They are not required, and will be called only if existing.

