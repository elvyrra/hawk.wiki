# Static files
Static files in a plugin must be put in the folder `static`. They're not accessible by HTTP while theyre are not been copied or compiled. This section explains how to call plugin static files in a controller or a view

## Add static files from controllers

It's possible in your controllers methods to expose Js and Css files. For the next sample, imagine we've got the following structure under the folder 'static' : 
``` 
static
|--img
|  |--image.png
|--js
|  |-- stock.js
|--less
|  |--stock.less
``` 

```php
<?php
// plugins/my-plugin/controllers/MyController.php

namespace hawk\Plugins\MyPlugin;

class MyController extends Controller{
    public function index(){
        // Get data to insert in the view
        ...

        /**
         * Add Javascript file
         */
        $this->addJavaScript($this->getPlugin()->getJsUrl('stock.js'));

        /**
         * Add Css File. This will build the less file as CSS then insert it
         */
        $this->addCss($this->getPlugin()->getCssUrl('stock.less'));

        /**
         * Add inline javascript
         */
        $this->addjavaScriptInline('alert("Hello wolrd!");');

        /**
         * Add inline Css         
         */
        $this->addCssInline('#stock-page{ background : red;}');
        
        // generate the view result
        return View::make(...);
    }
}
```

## Call static files from views
```html
<script src="{{ Plugin::get('stock')->getJsUrl('stock.js') }}"></script>

<link rel="stylesheet" href="{{ Plugin::get('stock')->getCssUrl('stock.js') }}" />

<img src="{{ Plugin::get('stock')->getStaticUrl('img/image.png') }}" />
```