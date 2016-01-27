# Initialize the plugin installer

As we saw in the chapter about a plugin structure, when you create a new plugin, a class `Installer` is created. this class must be defined (else the plugin instanciation will throw an exception) and extends the class `\Hawk\PluginInstaller`. This 