# Add language keys for your text

Hawk provides a multi-language system to allows your application be available in several languages. It means that developers have to use language keys to display static text, instead of write raw text in views.

## 1. Language files format
A language file can be placed where you want in your plugin (defaultly, it's in the folder `lang`) and must have the following basename format : `$plugin.$languageTag.lang`
* $plugin is usually the name of your plugin, but can be anything you want. The only constraints is that it must be unique in the application. For this reason, we recommend to apply the name of your plugin to it.
* $languageTag represents the ISO tag of the language that is translated in this file (en, fr, de, ar, ...etc)

Typically, for the plugin stock we got as sample in this wiki, we'll create the file `stock.en.lang`

Then, once you've created the file, the content format is really simple : 

```ini
; stock.en.lang
key1 = "My translation for key1 in English"

; key with parameters
welcome-message = "Hello {firstname}"

; Singular / Plural keys
elements-results[0] = "No result"
elements-results[s] = "1 result"
elements-results[p] = "{number} results"
```

## 2. Use translations in controllers
To call a translation in a controller, you need to use the class [Lang](http://hawk-app.github.io/phpdoc/class-Hawk.Lang.html), and the method 
```php 
Lang::get(string $langKey, array $param, int $number=0, string $language=LANGUAGE)
```

For example, to call the key 'elements-results' : 
```php
<?php

class StockController extends Controller{
    
    public function index(){
        // Get the number of all elements
        $number = StockElement::countByExample();

        return Lang::get('stock.elements-results', array(), $number);

        // To display the same translation, but in another language
        return Lang::get('stock.elements-results', array(), $number, 'de');
    }
}
```

## 3. Display translations in views
To display a language translation in a view, use the view plugin `text`. With the previous example, you just have to write : 

```html
{text key="stock.elements-results" number="{$number}"}
```

## 4. Expose translations to be accessible in JavaScript
You could need to use language keys in JavaScript, for example to display a confirmation message before performing an action. To do that, you must expose your key to JavaScript. By default, for performances, only keys in the language files 'javascript' and 'form' are exposed. To add your language keys from your controller : 

```php
<?php
// plugins/my-plugin/controllers/MyController.php

namespace hawk\Plugins\MyPlugin;

class MyController extends Controller{
    public function index(){
        // Get data to insert in the view
        ...

        $this->addKeysToJavascript($key1, $key2, $key3, ...);
        
        // generate the view result
        return View::make(...);
    }
}
```


Then in your javascript file, you'll be able to get it translation by : 
```javascript
alert(Lang.get('stock.welcome-message'));
```

