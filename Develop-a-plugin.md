# Develop plugins in a Hawk system

hawk is a modular system, it means that every feature you want to add in your application must be embed in a plugin. There are two types of plugins : 
* The main plugins (main, install, admin), that ensure the system to work at start, that you should not modify
* The feature plugins, that you develop under the folder "plugins"

This wiki will explain how to create your own plugin, install it, add the menu items to access it, and how to protect it with user permissions.

***
Create a new plugin
Structure of a plugin
Define the plugin installer
Define your routes
Create the plugin controllers
Create the plugin language files
