# Develop plugins in a Hawk system

hawk is a modular system, it means that every feature you want to add in your application must be embed in a plugin. There are two types of plugins : 
* The main plugins (main, install, admin), that ensure the system to work at start, that you should not modify
* The feature plugins, that you develop under the folder "plugins"

This wiki will explain how to create your own plugin, install it, add the menu items to access it, and how to protect it with user permissions.

***
## Create a new plugin
A new plugin is a folder in the main folder `plugins`, where you define the features you want to add. To create your plugin, Hawk integrates a form that will create the plugin structure. Go on your application, in the plugins manager :
(img menu-plugins.png)

Then click on the button "Create a plugin", fill the form that appears, and valid. The structure of the plugin is created.

Now, you can see in the folder "plugins" that a folder with the name you filled appears. Let's see the structure of your plugin.

## Structure of a plugin
The plugin folder contains the followin elements :

> * **classes** : This folder can contains utility classes you could need to develop for your plugin. Basically, a class is also integrated to this folder : Installer. This file **must never be removed**, because the class inside defines the actions to perform for your plugin on installation, activation, uninstallation and deactivation. Usually, installation will create the tables your plugin needs to work, activation will create the menu items to access it, and permissions to protect it, and deactivation and uninstallation do the opposite operations.

> * **controllers** : 

> * **lang** : 

> * **models** : 

> * **static** : 

> * **views** : 

> * **widgets** : 

> * **manifest.json** : 

> * **start.php** : 
