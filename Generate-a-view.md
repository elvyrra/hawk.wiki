# Generate a view

As said previsouly, hawk implements a MVC pattern. So the controller get the data with the models, and inject them in a view, before return it. This section is dedicated to views.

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

* `{if($c1)}...{elsif($c2)}...{else}...{/if}` : Conditionnal displaying. $c1 and $c2 are written in a PHP syntax like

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
    * **id** : Represents the id attribute that will be set on the accordion wrapper. Defaultly, a uniqid is generated.
    * **selected** : Represents the name (or index) of the first selected panel.
    * **panels** : Must an array, where each element is an associated array it self, contaning the following properties : 
        * **type** (optional, default 'default') : The type of panel (default, primary, info, success, warning or danger)
        * **id** (optional, default uniqid()) : The id attribute that will be set on the panel node.
        * **title** : The panel title, displayed in the panel header
        * **content** : The panel content

* `{button icon="trash" label="Delete" _attrs="{$attributes}" }` : Display a button with the icon 'trash' and the label 'Delete'. `$attributes` is an array contaning all the HTML attributes you want to apply on the button. You can also write each element of `$attributes` directly in the plugin parameters. For example : `{button icon="trash" label="Delete" class="btn-danger" onclick="clickFunction"}

* `{form id="form-id" content="{$formContent}"} : This will display the instanciated form that has the id 'form-id'. if 'content' is not defined, the default form displaying will be used, else, the form tag will have the content `$formContent`.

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

## 2. Create your own view plugins
This feature is not yet implemented, but will be available soon.