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

`pluginName represents the name of the plugin, `param1` and `param2` the parameters that will be transmitted to the plugin.

Basically, there exist the following plugins in Hawk : 

* 
