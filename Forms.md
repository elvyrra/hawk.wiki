# Forms

Hawk provides a powerful and efficient set of classes to manage your forms. Here is an overview of these classes : 
* **Form** : Generate, display and treat forms
* **FormFieldset** : Manage the fieldsets of a form
* **FormInput** : General class for inputs, select, textarea. This class has the following children classes : 
    * **ButtonInput** : inputs type="button"
    * **CheckboxInput** : inputs type="checkbox"
    * **ColorInput** : A text input with a color picker
    * **DatetimeInput** : Manage date format in a text input
    * **DeleteInput** : Display a input type="submit" that will be used to delete an element, by sending a request DELETE
    * **EmailInput** : Manage email format in a text input
    * **FileInput** : Manage input type="file"
    * **FloatInput** : Manage float numbers in a text input (extends NumberInput)
    * **HiddenInput** : Manage input type="hidden"
    * **HtmlInput** : Used to insert a simple HTML in a form (for a short description for example)
    * **IntegerInput** : Manage integers in a text input (extends NumberInput)
    * **NumberInput** : Parent class to manage number formats in a text input
    * **ObjectInput** : This is used to display an array as JSON
    * **PasswordInput** : Manage input type="password"
    * **RadioInput** : Manage radio buttons
    * **SelectInput** : Manage select boxes
    * **SubmitInput** : Manage input type="submit"
    * **TextInput** : Manage input type="text"
    * **TextareaInput** : Manage textarea
    * **TimeInput** : Manage the time format in a text input
    * **WysiwygInput** : Display a rich editor over a textarea

## Generate a form
Introduction : All the class and methods prototypes are available in [PHPDoc](http://hawk-app.github.io/phpdoc/class-Hawk.Form.html).

To generate a form, the system is the same that in lists, i.e you will construct a new form by calling the `Form` constructor, giving it an array of the form parameters. Let's start with an example, the form used in the users management, to display the form to add / edit a user : 

```php
<?php

$roles = array_map(function ($role) {
    return $role->getLabel();
}, Role::getAll('id'));
$user = User::getByUsername($this->username);

$form = new Form(array(
    'id' => 'user-form',
    'model' => 'User',
    'reference' => array('username' => $this->username),
    'fieldsets' => array(
        'general' => array(
            new TextInput(array(
                'name' => 'username',
                'required' => true,
                'unique' => true,
                'readonly' => $user && $user->id !== App::session()->getUser()->id,
                    'insert' => ! $user || $user->id === App::session()->getUser()->id,
                'label' => Lang::get($this->_plugin . '.user-form-username-label'),
            )),

            new EmailInput(array(
                'name' => 'email',
                'required' => true,
                'unique' => true,
                'readonly' => $user && $user->id !== App::session()->getUser()->id,
                'insert' => ! $user || $user->id !== App::session()->getUser()->id,
                'label' => Lang::get($this->_plugin . '.user-form-email-label'),
            )),

            new CheckboxInput(array(
                'name' => 'active',
                'label' => Lang::get($this->_plugin . '.user-form-active-label'),
            )),

            new SelectInput(array(
                'name' => 'roleId',
                'options' => $roles,
                'label' => Lang::get($this->_plugin . '.user-form-roleId-label')
            )),

            $user ? null :
            new PasswordInput(array(
                'name' => 'password',
                'required' => true,
                'label' => Lang::get($this->_plugin . '.user-form-password-label'),
                'encrypt' => array('Hawk\\Crypto', 'saltHash')
            )),

            $user ? null :
            new PasswordInput(array(
                'name' => 'passagain',
                'label' => Lang::get($this->_plugin . '.user-form-passagain-label'),
                'required' => true,
                'compare' => 'password',
                'independant' => true,
            )),

            new HiddenInput(array(
                'name' => 'createTime',
                'default' => time(),
            ))
        ),


        'submits' => array(
            new SubmitInput(array(
                'name' => 'valid',
                'value' => Lang::get('main.valid-button')
            )),

            new DeleteInput(array(
                'name' => 'delete',
                'value' => Lang::get('main.delete-button'),
                'notDisplayed' => !($user && $user->isRemovable()),
            )),

            new ButtonInput(array(
                'name' => 'cancel',
                'value' => Lang::get('main.cancel-button'),
                'onclick' => 'app.dialog("close")'
            ))
        ),
    ),
    'onsuccess' => 'app.dialog("close"); app.lists["admin-users-list"].refresh();'
));
```

Here is the list of the parameters you can set in the array for a form generation : 

> * **id** [string, mandatory] : The form id. This id will be set as id attribute of the generated form tag. It will be used  to get the form instance in another method that the one it has been generated in. For example, if you instanciate a form with id 'user-form', you'll be able to get it by `Form::getInstance('user-form')`. This attribute is used in JavaScript too, to get the correpondant form client side, by using `app.forms['user-form']`.
> * **name** [string, default the attribute id] : The name attribute that will be set on the form tag. If not set, this parameter will take the value of **id**.
> * **action** [string, default the current URI] : This parameter will set the attribute 'action' on the form tag, and represents the URL that will be called by form submission.
> * **method** [string, default 'post'] : The form submission method.
> * **model** [string, default 'GenericModel'] : The model that will be used to get and save data in the database. This can be ingored if the form does not treat database data (for example a contact form).
> * **reference** [array] : This parameter will be use to get find the model instance in the database. This can be ingored if the form does not treat database data (for example a contact form).
> * **object** [Object] : If you set this parameter, the form will treat the set object, ignoring the parameters **model** and **reference**.
> * **class** [string] : Additionnal class to applyon the form tag.
> * **columns** [integer, default 1] : This parameter is used in the default form displaying format, to define how many fieldsets by line will be displayed. For example, if you set 2, the second fielset will be displayed right to the first one, and not under it.
> * **autocomplete** [boolean, default true] : If set to false, the form cannot be autocompleted by the browser.
> * **upload** [boolean, default false] : If set to true, the form submission will upload files. Note that if a file input is present in the form instanciation, this parameter is automicallly set to true.
> * **fieldsets** [array] : The fieldsets contained in the form. each fieldset is an array containing the parameter 'legend' (optionnal), and the list of the inputs instances in it.
> * **inputs** [array] : If you don't want to set any fieldset in the form, you can simply declare the form inputs in this array. Each element must be a FormInput instance.
> * **nomessage** [boolean, default false] : If set to true, then when the submission treatment ends, no message will be returned to the client.

### FormInput parameters
In the example above, you can see that, like forms, form inputs are declared using an array parameter too. Here is the list of available parameters for inputs : 

> * **name** [string, mandatory] : This parameter will be the attribute 'name' on the input. If no parameter **field** is set for this input, **name** will be the column name to get on the model instance in the form.
> * **field** [string] : The column name to get on the model instance of the form.
> * **id** [string] : The attribute 'id' to set on the input tag. If not set, a uniqid will be created. Use this parameter only if you need to get the input tag with it id selector.
> * **default** [string] : This can be used when you wan to set a default value to the input, for example in a form for a new element.
> * **value** [string] : This parameter can be used if you want to force the value of the input (i.e a hidden input aking the modification date of the element).
> * **required** [boolean, default false] : If set to true, then the form will check this input has been filled
> * **emptyValue** [string, default ''] : You can set this parameter to override the value considered as empty. It can be used for example in a selectbox, where the value '' is correct, and the invitation value is '-'.
> * **pattern** [string] : The regular expression the input must validate. The value of this parameter must be a valida regular expression, with '/' as delimiter. This delimiter is forced to '/' because the pattern will be send to client for JavaScript validation.
> * **errorAt** : This parameter is used if you want the format errors on the input to be displayed on another input. it can be useful, for example if you need an id in a hidden input, that is dynamically set from a text input value.
