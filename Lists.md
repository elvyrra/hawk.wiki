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
* [string] **id** (mandatory) : The list identifier. This id will be written as attribute of the HTML list wrapper
* [string] **action** (default the current URI) : The URI that will be used to refresh the list
* [array] **controls** : This array contains the buttons to display on the top of the list. Each element ef this array is an array itself, contaning the button parameters.
* [array] **fields** : This array contains all the columns definitions to display in the list. We'll see how to define the fields and their properties later.
* [array] **sorts** : The default sort directive to put on the list. The keys of this array represents the fields, and the values, the sort directions (DB::SORT_ASC or DB::SORT_DESC).
* [array] **binds** : This parameter is used only if the parmeter **filter** is a string containing a SQL expression, and contains the binded values to send to the database
* [int] **page** : The default page to display( default 1)
* [string] **model** : Represents the classname of the model to use to get the data. If this parameter is set, you won't have to set the parameters **table**, **reference** or **dbname**. All the information will be taken in the model class definition. All data taken from the database will be exported as instances of this model.
* [string] **table** : You can define the table (or table join) where you want to retrieve data to display in the list.
* [string|array] **reference** : This fields contain the field name that will be used to index the retrived data from the database. It can be a string contaning the field name, or an array of one element, containing in the key the field name in the SQl format, and as value the alias of this field. This can be useful if you set a table join in the parameter **table**.
* [string|array|DBExample] **filter** : This parameters is the default filter to apply on the list. For example, it could be a filter on the elements which the autorId is the logged user. This parameter can have three formats : 
    * string : In this case, **filter** must be a valid SQL WHERE expression, without prepared statements
    * array : in this case, **filter** is an array contaning two elements. The first one must be a valid SQL WHERE prepared statement, and the second one contains the binded values
    * DBExample : You can also provide a DBExample as filter (recommended)
* [string] **dbname** : This string represents the DB instance name where to get data
* [array] **data** : This parameter can be used if you want to display a static (or calculated) set of data in the list. If this parameter is set and not null, then the parameters **model**, **table**, **binds**, **reference**, **filter**, **dbname**, **group** will be ignored. Pagination, sorts and searches are available on static data.
* [array] **group** : This parameter can be used if you want to group data in your SQL research
* [mixed] **selected** : If you set this parameter, then the line which the index value (see **reference** parameter) has this value will be highlighted.
* [string|callable] **lineClass** : This is used to add a class on the list result lines. If you set a static string, then it will be applied on each line. You can also apply a function, taking a result line as parameter, and that will return the class to apply on each line, depending on it values.
* [boolean] **navigation** (default true) : If set to false, the navigation bar won't be displayed.
* [boolean] **noHeader** (default false) : If set to true, the column headers won't be displayed.
* [string] **emptyMessage** : Set this parameter if you want to override the default message that appears when no result are available in the list.

# Display a list

