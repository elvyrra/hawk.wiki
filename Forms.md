# Forms

Hawk provides a powerful and efficient set of classes to manage your forms. Let's an overview of these classes : 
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
