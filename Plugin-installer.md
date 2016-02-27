# Initialize the plugin installer

As we saw in the chapter about a plugin structure, when you create a new plugin, a class `Installer` is created. this class must be defined (else the plugin instanciation will throw an exception) and extends the abstract class `\Hawk\PluginInstaller`.

To be used, a plugin needs to be installed and activated. These two steps are important to let the application administrator to install the plugin, then manage it settings, and finally activate it to be visible to the users.

## Methods to define
Four methods must be defined because they are abstract in `\Hawk\PluginInstaller` :

* **install()** : This method will be executed after the default installation that add the plugin in the database. Usually, this method will create the tables the plugin needs to work. If no specific action is expected for your plugin installation, just define the method prototype.

* **uninstall()** : This method is executed after the plugin has been removed from the database. Usually, it drops the tables that have been created in the method `install`.

* **activate()** : This method is executed after the flag 'active' has been passed to 1 in the database. Usually, in this method, you will create the menu items to access your plugin pages, and the permissions to protect it routes. Your plugin will not be accessible while the application administrator did not activate the plugin. 

* **deactivate()** : This method is executed after the flag 'active' has been passed to 0 in the database. Usually, it removes the permissions and menu items that have been created in the method `activate`.

# Settings
Another method, `settings()`, is commented by default in the plugin installer. This method is not required. It must be defined when you want the administrator can modify plugin preferences. In this method, you will usually generate a form that will be displayed to the user when he clicks on the button "settings" on the plugins management page. The best practice for this method is to generate a form, then if it is submitted (`$form->submitted()`), you will register the form value in the table Option of your database, else, you will display the form (`return $form->display();`).

# Updates
Other methods can be defined in your plugin in each release you push in production. For instance, if you pushed a new version v1.5.2, you can implement the method `public function v1_5_2()`. The actions implemented in this method will be executed when the plugin is updated to this version. These methods usually are implemented when you have database modifications between two versions, and needs to apply them when the user updates the plugin. They are not required, and will be called only if existing.


# Exemple
You create a new plugin **stock**, that needs a table **StockElement**, and will be accessible with a menu and sub menu. The installer will look like :

```php
<?php

namespace Hawk\Plugins\Stock;

class Installer extends PluginInstaller{
    /**
     * Install the plugin
     */
    public function install(){
        // Create the table (the table name is built from the model class StockElement)
        App::db()->query('CREATE TABLE IF NOT EXISTS ' . StockElement::getTable() . '(
            id INT(11) PRIMARY KEY AUTO_INCREMENT,
            name VARCHAR(128),
            quantity INT(11)
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8');
    }


    /**
     * Activate the plugin
     */
    public function activate(){
        Permission::add($this->_plugin . '.manage', 0, 0); // Create the permission to manage the stock

        $menu = MenuItem::add(array(
            'plugin' => $this->_plugin, // The name of the current plugin is stored in $this->_plugin
            'name' => 'menu',
            'labelKey' => $this->_plugin . '.menu-title' // This key will be taken in the language file to display the label on the menu
        ));

        MenuItem::add(array(
            'plugin' => $this->_plugin,
            'name' => 'stock',
            'labelKey' => $this->_plugin . '.menu-item-book-title',
            'action' => 'stock-index', // This is the name of the route this menu goes to
            'target' => 'newtab' // The page will be open in a new application tab
        ));
    }


    /**
     * Deactivate the plugin
     */
    public function deactivate(){
        // Remove the menus
        $items = MenuItem::getPluginMenuItems($this->_plugin);
        foreach($items as $item){
            $item->delete();
        }

        // Remove the permissions
        $permissions = Permission::getPluginPermissions($this->_plugin);
        foreach($permissions as $permission){
            $permission->delete();
        }
    }

    /**
     * Uninstall the plugin
     */
    public function uninstall(){
        App::db()->query('DROP TABLE IF EXISTS ' . StockElement::getTable());
    }
}
```

Now, let's imagine you want to purpose to the administrator to limit the quantity to each element. You will write the following :
```php
<?php

namespace Hawk\Plugins\Stock;

class Installer extends PluginInstaller{
    ...

    /**
     * Settings
     */
    public function settings(){
        $form = new Form(array(
            'id' => 'stock-settings-form',
            'fields' => array(
                new CheckboxInput(array(
                    'name' => 'limit-quantity',
                    'label' => 'do you want to limit quantity of each element in the stock ?',
                    'labelWidth' => 'auto'
                )),

                new IntegerInput(array(
                    'name' => 'max-quantity',
                    'label' => 'Max quantity',
                    'min' => 0
                )),

                new SubmitInput(array(
                    'name' => 'valid',
                    'value' => 'Save'
                ))
            ),
            'onsuccess' => 'app.dialog("close")' // Will close the dialog box when the form is correctly submitted
        ));

        if(!$form->submitted()){
            return $form->display(); // Display the form
        }
        else{
            try{
                // Register the plugin options
                Option::set(array(
                    'stock.limit-quantity' => $form->getData('limit-quantity')
                    'stock.max-quantity' => $form->getData('max-quantity')
                );

                // Return the form has been correctly treated
                return $form->response(Form::STATUS_SUCCESS);
            }
            catch(\Exception $e){
                // Return an error occurred
                return $form->response(Form::STATUS_ERROR, $e->getMessage());
            }
        }
    }
}
```


Now, you are developing a new version v1.2.0 of your plugin, and you add the column `description` in the table `book`. Then you will have to modify the method install, and create the method v1_2_0 like this : 

```php
<?php

namespace Hawk\Plugins\Stock;

class Installer extends PluginInstaller{
    /**
     * Install the plugin
     */
    public function install(){
        // Create the table (the table name is built from the model class StockElement)
        App::db()->query('CREATE TABLE IF NOT EXISTS ' . StockElement::getTable() . '(
            id INT(11) PRIMARY KEY AUTO_INCREMENT,
            name VARCHAR(128),
            description VARCHAR(1024),
            quantity INT(11)
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8');
    }


    ...

    /**
     * Update to V1.2.0
     */
    public function v1_2_0(){
        App::db()->query('ALTER TABLE ' . StockElement::getTable() . ' ADD COLUMN description VARCHAR(1024) AFTER name');
    }
}
```