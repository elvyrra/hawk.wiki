# Lists of elements

Hawk provides a powerful library that allows you to generate lists of elements, that are customisable, fast to generate and can be sorted, filtered, and paginated. The class allowing this feature is [ItemList](http://hawk-app.github.io/phpdoc/class-Hawk.ItemList.html).

# Generate a list
Generating a list is performed calling ItemList constructor. The following example is the constructor for the list displaying the users of a Hawk application.

```php
<?php
// No display the default user 'Guest'
$example = array('id' => array('$ne' => User::GUEST_USER_ID));

$list = new ItemList(array(
    'id' => 'admin-users-list',
    'model' => 'User',
    'action' => App::router()->getUri('list-users'),
    'reference' => 'id',
    'filter' => new DBExample($example),
    'controls' => array(
        array(
            'icon' => 'plus',
            'label' => Lang::get($this->_plugin . '.new-user-btn'),
            'class' => 'btn-success',
            'href' => App::router()->getUri("edit-user", array('username' => '_new')),
            'target' => 'dialog',
        ),
    ),
    'fields' => array(
        'actions' => array(
            'independant' => true,
            'display' => function ($value, $field, $user) {
                $return = Icon::make(array(
                    'icon' => 'pencil',
                    'class' => 'text-primary',
                    'href' => App::router()->getUri('edit-user', array('username' => $user->username)),
                    'target' => 'dialog'
                ));
                if($user->isRemovable()) {
                    $return .= Icon::make(array(
                        'icon' => 'close',
                        'class' => 'text-danger delete-user',
                        'data-user' => $user->username
                    ));

                    $return .= $user->active ?
                        Icon::make(array(
                            'icon' => 'lock',
                            'class' => 'text-warning lock-user',
                            'data-user' => $user->username
                        )) :

                        Icon::make(array(
                            'icon' => 'unlock',
                            'class' => 'text-success unlock-user',
                            'data-user' => $user->username
                        ));
                }

                return $return;
            },
            'search' => false,
            'sort' => false,
        ),
        'username' => array(
            'label' => Lang::get($this->_plugin . '.users-list-username-label'),
        ),

        'email' => array(
            'label' => Lang::get($this->_plugin . '.users-list-email-label'),
        ),

        'roleId' => array(
            'label' => Lang::get($this->_plugin . '.users-list-roleId-label'),
            'sort' => false,
            'search' => array(
                'type' => 'select',
                'options' => call_user_func(function () {
                    $options = array();
                    foreach(Role::getAll('id', array('id')) as $id => $role){
                        $options[$id] = Lang::get('roles.role-' . $id . '-label');
                    }
                    return $options;
                }),
                'invitation' => Lang::get($this->_plugin . '.user-filter-status-all')
            ),
            'display' => function ($value) {
                return Lang::get('roles.role-' . $value . '-label');
            }
        ),

        'active' => array(
            'label' => Lang::get($this->_plugin . '.users-list-active-label'),
            'search' => false,
            'sort' => false,
            'class' => function ($value) {
                return 'bold ' . ($value ? 'text-success' : 'text-danger');
            },
            'display' => function ($value) {
                return $value ? Lang::get($this->_plugin . '.users-list-active') : Lang::get($this->_plugin . '.users-list-inactive');
            }
        ),

        'createTime' => array(
            'label' => Lang::get($this->_plugin . '.users-list-createTime-label'),
            'search' => false,
            'display' => function ($value) {
                return date(Lang::get('main.date-format'), $value);
            },
        ),
    )
));
```

Let's see all the parameters we can set in a list : 
* **id** [string] (mandatory) : The list identifier. This id will be written as attribute of the HTML list wrapper.
* **action** [string] (default the current URI) : The URI that will be used to refresh the list.
* **controls** [array] : This array contains the buttons to display on the top of the list. Each element of this array is an array itself, containing the button parameters.
* **fields** [array] : This array contains all the columns definitions to display in the list. We'll see how to define the fields and their properties later.
* **sorts** [array] : The default sort directive to put on the list. The keys of this array represents the fields, and the values, the sort directions (DB::SORT_ASC or DB::SORT_DESC).
* **binds** [array] : This parameter is used only if the parameter **filter** is a string containing a SQL expression, and contains the bind values to send to the database
* **page** [int] : The default page to display( default 1)
* **model** [string] : Represents the classname of the model to use to get the data. If this parameter is set, you won't have to set the parameters **table**, **reference** or **dbname**. All the information will be taken in the model class definition. All data taken from the database will be exported as instances of this model.
* **table** [string] : You can define the table (or table join) where you want to retrieve data to display in the list.
* **reference** [string|array] : This fields contain the field name that will be used to index the retrieved data from the database. It can be a string containing the field name, or an array of one element, containing in the key the field name in the SQl format, and as value the alias of this field. This can be useful if you set a table join in the parameter **table**.
* **filter** [string|array|DBExample] : This parameters is the default filter to apply on the list. For example, it could be a filter on the elements which the autorId is the logged user. This parameter can have three formats : 
    * string : In this case, **filter** must be a valid SQL WHERE expression, without prepared statements
    * array : in this case, **filter** is an array containing two elements. The first one must be a valid SQL WHERE prepared statement, and the second one contains the bind values
    * DBExample : You can also provide a DBExample as filter (recommended)
* **dbname** [string] : This string represents the DB instance name where to get data
* **data** [array] : This parameter can be used if you want to display a static (or calculated) set of data in the list. If this parameter is set and not null, then the parameters **model**, **table**, **binds**, **reference**, **filter**, **dbname**, **group** will be ignored. Pagination, sorts and searches are available on static data.
* **group** [array] : This parameter can be used if you want to group data in your SQL research
* **selected** [mixed] : If you set this parameter, then the line which the index value (see **reference** parameter) has this value will be highlighted.
* **lineClass** [string|callable] : This is used to add a class on the list result lines. If you set a static string, then it will be applied on each line. You can also apply a function, taking a result line as parameter, and that will return the class to apply on each line, depending on it values.
* **navigation** [boolean] (default true) : If set to false, the navigation bar won't be displayed.
* **noHeader** [boolean] (default false) : If set to true, the column headers won't be displayed.
* **emptyMessage** [string] : Set this parameter if you want to override the default message that appears when no result are available in the list.


## The columns parameters
In the parameters `fields` of your list parameters array, you will set all the columns to be displayed in the list. When the list will be constructed, each parameter array under `field` will be used to create a ItemListField. The keys of this array represent the column names, corresponding the list model properties (i.e by default, the table column names in the database). Here is the list of the parameters you can set for a list field :

* **field** [string] : This parameter is the name of the field to get in the database. By default, if you don't set this parameter, the field name will be the one you set as key.
* **class** [string|callable] : Used to set a class to the cell containing the field value. It can be a static string, or a function, getting three parameters : $value, $field (the parameter array itself), $line (the line data)
* **title** [string|callable] : Used to set the attribute 'title' to the cell containing the field value. It can be a static string, or a function, getting three parameters : $value, $field (the parameter array itself), $line (the line data)
* **href** [string|callable] : Used to set the URL to load when the cell is clicked. It can be a static string, or a function, getting three parameters : $value, $field (the parameter array itself), $line (the line data)
* **target** [string|callable] : Used to set the application section the page defined by **href** will be loaded. It can be a static string, or a function, getting three parameters : $value, $field (the parameter array itself), $line (the line data)
* **onclick** [string|callable] : Used to set the JavaScript actions to execute on the cell click. It can be a static string, or a function, getting three parameters : $value, $field (the parameter array itself), $line (the line data)
* **style** [string|callable] : Used to set the attribute `style` on the cell. It can be a static string, or a function, getting three parameters : $value, $field (the parameter array itself), $line (the line data).
* **unit** [string|callable] : Used to set a unit to display after the cell value ($, €, ms, mL, ...). It can be a static string, or a function, getting three parameters : $value, $field (the parameter array itself), $line (the line data).
* **display** [string|callable] : This parameter is very useful when you want to customize the content of the cell, depending on the cell value. It can be a static string, or a function, getting three parameters : $value, $field (the parameter array itself), $line (the line data)
* **sort** [boolean] : Set this parameter to false if you don't want the column to be sortable
* **search** [boolean|array] : Defines the properties of the search field in the column header
    * false : Do not display the search field
    * true : Display a simple text input to search
    * array : Define an array with the search properties if you want to display other than a simple text input : 
        * type : 'select', 'checkbox', 'date', 'text'
        * options (only for 'select' type) : The options to display in the select box
        * invitation (only for 'select' type) : The label to display for no filter
* **independant** [boolean, default false] : This parameter can be used if a column does not exists in the database, and only depends on the other columns.
* **label** [string] : The label to display in the column header
* **hidden** [boolean, default false] : To hide a column. This parameter can be useful when you need a field to calculate another independant one, but you don't want to display it.


# Display a list
## Display from the controller
```php
<?php

$list = new ItemList($param);

return $list->display();
```

Lists have two display modes : full and refresh. The **full** mode will display all the list, with navigation bar and columns headers. The **refresh** mode will only display the content of the list. The **refresh** mode is typically used when you make a research or a sort on a column, or when you navigate between the list pages.
Hawk manages itself the mode calculation, sending a query parameter `_refresh` to refresh the list.

Note that if you want to display a list in a whole page, you'll have to check if you need to display the whole page, or only to refresh the list. For example : 

```php
<?php

$list = new ItemList(...);

if($list->isRefreshing()){
    return NoSidebarTab::make(array(
        'title' => 'My-title',
        'icon' => 'times',
        'page' => $list
    ))
}
else {
    return $list->display();
}
```

## Display a list in a view
The class `ItemList` overrides the method `__toString`, that is useful to display it in a view. Then, when you send a list as variable in a view, you can simply display it by : 

```html
...
<div>
    {{ $list }}
</div>
...
```