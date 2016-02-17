# Lists of elements

Hawk provides a powerful library that allows you to generate lists of elements, that are customisable, fast to generate and can be sorted, filtered, and paginated. The class allowing this feature is [ItemList](http://hawk-app.github.io/phpdoc/class-Hawk.ItemList.html).

# Generate a list
Generating a list is made by the ItemList constructor : 
```php
<?php
$list = new ItemList(array $param);
```

Let's see all the parameters we can set in a list : 
* **id** (mandatory) : The list identifier. This id will be written as attribute of the HTML list wrapper
* **action** (default the current URI) : The URI that will be used to refresh the list
* **model** : 

# Display a list

