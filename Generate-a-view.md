# Generate a view

As said previsouly, Hawk implements a MVC pattern. So the controller get the data with the models, and inject them in a view, before return it. This section is dedicated to views.

Views in hawk are html files, usually with the extension .tpl (you can change the extension if you want). We'll first see the syntax in a view, then how to use them in a controller.

## 1. Views syntax
Read the following example, that uses the most common tags in views : 

```html
<h1>{text key='my-plygin.my-page-title'}</h1>
<div>
    <ul>
        <li>Your firstname : {{ $firstname }}</li>
        <li>Your lastname : {{ $lastname }}</li>
        <li>Your contacts :
            <ul>
                {foreach($contacts as $contact)}
                    <li>
                        {if($contact->fullname)}
                            {{ $contact->fullname }}
                        {else}
                            {{ $contact->firstname }}
                        {/if}
                    </li>
                {/foreach}
            </ul>
        </li>
    </ul>
</div>
```

A view file is an HTML file that use specific tags to display data. All tags are wrapped by '{ }' or '{{ }}'. Following is an overview of all authorized tags in views : 

* `{{ $variable }}` : This will display the variable `$variable`. Between the braces, you can write a variable, a ternar expression, a full PHP expression, ...etc : 
```html
{{ $var }}
{{ $var ? htmlentities($var) : 'Hello' }}
```

* `{if($c1)}...{elsif($c2)}...{else}...{/if}` : Conditional displaying. $c1 and $c2 are written in a PHP syntax like

* `{foreach($array as $index => $key)}...{/foreach}` : Loop on an array

* `{for($i = 0; $i< $len; $i++)}...{/for}` : Loop on an index

* `{while($condition)}...{/while}` : Loop on a condition

* `{assign name="varname"}...{/assign}` : This syntax is very useful to assign a part of the template to a variable name, that could be used many times in the rest of the view : 
```html
{assign name="var"}
    <div>Hello</div>
{/assign}

{foreach(range(0,1) as $i)}
    {{ $var }}
{/foreach}

<!-- This will display <div>Hello</div><div>Hello</div> -->
```

* `{en}...{/en}` : This is used to display the html between the tags only if the current language is 'en'. This can be extended to all the languages defined in the application.
```html
{en}Hello{/en}{fr}Bonjour{/fr}

<!-- In english, this will display 'Hello'. In French, this will display 'Bonjour' -->
```

### Views plugins
Another aspect that is very powerful in views is the views plugins. Views plugins are snippets that you can insert in your views with parameters to factorise your views. The syntax to insert a plugin in a view is the following : 
```html
{pluginName param1="static value" param2="{$dynamicValue}"}
```

`pluginName` represents the name of the plugin, `param1` and `param2` the parameters that will be transmitted to the plugin.

We'll see just after that how to develop your own view plugin. Basically, there exist the following plugins in Hawk : 

* `{accordion id="accordionId(optional)" panels="{$panels}" selected="{$selectedPanel}" }` : This displays an accordion on the panels defined in `$panels`. 
    * **id** : Represents the id attribute that will be set on the accordion wrapper. By default, a uniqid is generated.
    * **selected** : Represents the name (or index) of the first selected panel.
    * **panels** : Must an array, where each element is an associated array it self, containing the following properties : 
        * **type** (optional, default 'default') : The type of panel (default, primary, info, success, warning or danger)
        * **id** (optional, default uniqid()) : The id attribute that will be set on the panel node.
        * **title** : The panel title, displayed in the panel header
        * **content** : The panel content

* `{button icon="trash" label="Delete" _attrs="{$attributes}" }` : Display a button with the icon 'trash' and the label 'Delete'. `$attributes` is an array containing all the HTML attributes you want to apply on the button. You can also write each element of `$attributes` directly in the plugin parameters. For example : `{button icon="trash" label="Delete" class="btn-danger" onclick="clickFunction"}

* `{form id="form-id" content="{$formContent}"} : This will display the instantiated form that has the id 'form-id'. if 'content' is not defined, the default form displaying will be used, else, the form tag will have the content `$formContent`.

* `{import file="filename.tpl"}` : This import another view in the current view. all the execution context will be transmitted to the imported view. The paths defined in the attribute 'file' is relative to the current view path, except if you start the path by '/'.

* `{panel type='info' id='panel-id' icon='book' title='panel title' content='{$content}'}` : This display a panel, with the same format as accordion panels

* `{tabs id="tabId(optional)" tabs="{$tabs}" selected="{$selectedTab}" }` : This displays a tabset. Attributes have the same format as in 'accordion' plugin, except 'panels' which is renamed 'tabs'.

* `{text key="my-plugin.my-key" param1="{$param1}" param2="{$param2}" number="{$number}"}` : This will display a language key translation (Language keys are explained in [[Language keys]]). For instance, if you have, in the plugin 'main', the key `welcome-message="Hello {firstname} {lastname}"`, Then to display it in the view, you have to write `{text key=main.welcome-message" firstname="Mike" lastname="Tyson"}. The parameter **number** is used when the language key has many translations, for singular and plural. For example, you could have something like that :

```ini
; plugin stock
elements-results[0] = "No element"
elements-results[s] = "{number} element"
elements-results[p] = "{number} elements"
```

Then, in your views, you'll write  `{text key="stock.elements-result" number="{$number}"}`

* `{uri action="route-name" param1="value1" ...}`: Display an URI, based on the defined routes in your application

* `{widget class="{$widgetClassname}"}`: Display a widget in your view. (widgets will be explained in [[widgets]])

=== 

### Create your own view plugins
This feature is not yet implemented, but will be available soon.

===

## 2. Generate a view and inject data

We saw how to write a view. This section will now explain how to use them in a controller to return a view to the client.
The class [View](http://hawk-app.github.io/phpdoc/class-Hawk.View.html) is here to do that. The most useful method in this class is the static method `View::make(string $tplfilename, array $data)`. Let's how to use it with a little sample : 

```html
<!-- plugins/my-plugin/views/my-view.tpl -->

<h1>{text key='my-plygin.my-page-title'}</h1>
<div>
    <ul>
        <li>Your firstname : {{ $profile->firstname }}</li>
        <li>Your lastname : {{ $profile->lastname }}</li>
        <li>Your contacts :
            <ul>
                {foreach($profile->contacts as $contact)}
                    <li>
                        {if($contact->fullname)}
                            {{ $contact->fullname }}
                        {else}
                            {{ $contact->firstname }}
                        {/if}
                    </li>
                {/foreach}
            </ul>
        </li>
    </ul>
</div>
```

To generate the result from this view, in your controller, you'll have to write : 

```php

<?php
// plugins/my-plugin/controllers/MyController.php

namespace hawk\Plugins\MyPlugin;

class MyController extends Controller{
    public function index(){
        // Get data to insert in the view
        $user = App::session()->getUser();
        $profile = (object) $user->getProfileData();
        $profile->contacts = UserContact::getByExample(new DBExample(array(
            'userId' => $user->id
        )));

        // generate the view result
        return View::make(
            $this->getPlugin()->getView('my-view.tpl'), 
            array(
                'profile' => $profile
            )
        );
    }
}