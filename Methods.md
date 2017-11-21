# ritsu API
The main API of the ritsu.js library. Simply access this by calling `ritsu` in your JavaScript code.

## .initialize()
> returns the `ritsu` object itself

### _.initialize(options)_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)
**Parameter** : options <br>
**Type** : Plain javascript `Object` <br>
**Description** : A set of key/value pairs that configure ritsu.js

For more information check out the [Configuration](https://github.com/NYPD/ritsu.js/wiki/Configuration) page.

#### Example:
```javascript
ritsu.initialize({
  useBootstrap3Stlying: true,
  autoMarkInvalidFields: false,
  autoShowErrorMessages: true
});
```

## .storeInitialFormValues()
> returns the `ritsu` object itself

### _.storeInitialFormValues()_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

This signature does not accept any arguments.

### _.storeInitialFormValues($selector)_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

**Parameter** : $selector <br>
**Type** : jQuery `Object` <br>
**Description** : A jQuery object containing form elements

### _.storeInitialFormValues(element)_ [<sub><sup>added in v1.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.1.0)

**Parameter** : element <br>
**Type** : HTML `Element` <br>
**Description** : An object of the DOM

### _.storeInitialFormValues(elementArray)_ [<sub><sup>added in v1.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.1.0)

**Parameter** : elementArray <br>
**Type** : HTML Element `Array` <br>
**Description** : An object array / []

### _.storeInitialFormValues(cssSelector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : cssSelector <br>
**Type** : CSS `Selector` <br>
**Description** : A CSS element selector

---

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
document.querySelectorAll('input, textarea, select');
```
Otherwise it will use whatever object selector was passed into it.

> e.g. `$(#cool-form .numeric-input)` / `document.querySelector('input')` / `.class-name`.

If you pass in a container selector instead, ritsu.js will search for any inputs/textareas/selects within that container.

> e.g. `$('form')` / `document.querySelector('form')` / `#cool-form`

It will then loop through all the elements to store all the current values of the particular element. If the element is of `type="radio"` or `type="checkbox"`, ritsu.js will store the current state of it (if it's currently selected/checked). If the input is of `type="file"` it insteads stores a simple file hash of `file name + file size`.

For example: `"cool-beans.png1523"`

So the above example is a file name of "cool-beans.png" and with a size of 1523 bytes. If there is no file attached to the file input the file will simply be `undefined`. To make sure this initial value for a file input matches at later time, make sure you set up the `data-simple-file-hash` attribute as described in the [.isFormDirty()](#isformdirty) method. Though unlikely, it is possible for two completely different files to have the same simple file hash. This solution was chosen to not have to mess around with the actual bits and bytes of the file.

These values are then stored on the element itself in a [data] attribute `data-initial-value=""`. One can access this value anytime by doing:

```javascript
   element.getAttribute('data-initial-value');
```

In fact, this is how ritsu interacts with this value in the [isformdirty()](#isformdirty), [getInitialFormValue()](#getinitialformvalue), and [resetinitialFormValues()](#resetinitialformvalues) methods.

### Example:
```html
<form id="user-form">
  <input class="numeric numeric-whole" type="text" value="50">
</form>
```
```javascript

var $userFormInputs = $('#user-form input');

//The value "50" will be stored
ritsu.storeInitialFormValues($userFormInputs);
```

## .getInitialFormValue()
> returns a javascript `String`

### _.getInitialFormValue($selector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : $selector <br>
**Type** : jQuery `Object` <br>
**Description** : A jQuery object containing form elements

### _.getInitialFormValue(element)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : element <br>
**Type** : HTML `Element` <br>
**Description** : An object of the DOM

### _.getInitialFormValue(cssSelector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : cssSelector <br>
**Type** : [CSS Selector](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) <br>
**Description** : A CSS element selector

---

ritsu.js will return the initial value of the particular element passed in as the argument as a `String`. If the element is a `type="radio"` or `type="checkbox"`, the words "true" or "false" will be returned depending if the elements were checked/selected. If the element is a `type="file"` the simple file hash will be returned. More information on the file hash can be found in the [.storeInitialFormValues()](#storeinitialformvalues) description.

**Selector Note**:
> This method works like other ritsu methods in how the selector or elements passed in are treated, however, passing in a selector/element that results in a single element is optimal. For example, if one calls this method without passing any arguments it will result in ritsu finding all the form inputs on the DOM and then returning the **first** element's initial value for the array of form inputs it found. This is most likely not  the element you wanted to get the initial value for. <br><br>
Please just make sure to specify a particular single element or make sure the selector/array you are passing only contains one element.

## .resetInitialFormValues()

> returns the `ritsu` object itself

##### *Note:*
> Since v1.2.0 this method was actually called `resetIntialFormValues` (it was spelled wrong). v1.2.3 corrected this spelling but still kept the old spelling for backwards compatibility. `resetIntialFormValues` is effectively deprecated and should not be used.

### _.resetInitialFormValues()_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

This signature does not accept any arguments.

### _.resetInitialFormValues($selector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : $selector <br>
**Type** : jQuery `Object` <br>
**Description** : A jQuery object containing form elements

### _.resetInitialFormValues(element)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : element <br>
**Type** : HTML `Element` <br>
**Description** : An object of the DOM

### _.resetInitialFormValues(elementArray)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : elementArray <br>
**Type** : HTML Element `Array` <br>
**Description** : An object array / []

### _.resetInitialFormValues(cssSelector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : cssSelector <br>
**Type** : CSS `Selector` <br>
**Description** : A CSS element selector

---

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
document.querySelectorAll('input, textarea, select');
```
Otherwise it will use whatever object selector was passed into it.

> e.g. `$(#cool-form .numeric-input)` / `document.querySelector('input')` / `.class-name`.

If you pass in a container selector instead, ritsu.js will search for any inputs/textareas/selects within that container.

> e.g. `$('form')` / `document.querySelector('form')` / `#cool-form`

It will then loop through all the elements reverting the element's value to its initial value based on when [.storeInitialFormValues](#storeinitialformvalues) was called. If the element is a `type="radio"` or `type="checkbox"`, the checked/selected state will be reverted back. If the element is a `type="file"` it will be **completely reset** and all file data removed regardless of what the initial value / file hash was. This is in part due to security reasons of modifying files in the JavaScript.

## .isFormDirty()
> returns a javascript `boolean`

### _.isFormDirty()_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

This signature does not accept any arguments.

### _.isFormDirty($selector)_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

**Parameter** : $selector <br>
**Type** : jQuery `Object` <br>
**Description** : A jQuery object containing form elements

### _.isFormDirty(element)_ [<sub><sup>added in v1.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.1.0)

**Parameter** : element <br>
**Type** : HTML `Element` <br>
**Description** : An object of the DOM.

### _.isFormDirty(elementArray)_ [<sub><sup>added in v1.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.1.0)

**Parameter** : elementArray <br>
**Type** : HTML Element `Array` <br>
**Description** : An object array/ [].

### _.isFormDirty(cssSelector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : cssSelector <br>
**Type** : CSS `Selector` <br>
**Description** : A CSS element selector

---

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
document.querySelectorAll('input, textarea, select');
```
Otherwise it will use whatever object selector was passed into it.

> e.g. `$(#cool-form .numeric-input)` / `document.querySelector('input')` / `.class-name`.

If you pass in a container selector instead, ritsu.js will search for any inputs/textareas/selects within that container.

> e.g. `$('form')` / `document.querySelector('form')` / `#cool-form`

It will then loop through all the elements checking its current value to the value previously stores using the [.storeInitialFormValues()](#storeinitialformvalues). Remember to call that method at least once prior to calling this one or else you will get false positives. For more information on how certain types of inputs are stored see the [.storeInitialFormValues()](#storeinitialformvalues) method.

An extra step must potentially be done when comparing inputs of `type="file"`. If you have a form where users get to edit previously uploaded files, you will need to give that particular file input a data attribute of `data-simple-file-hash`. The value of that attribute will have to be a String hash of `file name + file size`.

* file name
  * Name of the file along with the extension e.g. "cool-beans.png"
* file size
  * The size of the file in bytes

Failure to provide this data attribute in this particular scenario will result in ritsu.js flagging this input as dirty when in reality it might have never changed. If you have no file specified on page load simply leave out the `data-simple-file-hash` or make it `data-simple-file-hash=""`.

#### Example:
```html
<form id="user-form">
  <input class="numeric numeric-whole" type="text" value="50">
</form>
```
```javascript
var $userFormInputs = $('#user-form input');

//The value "50" will be stored
ritsu.storeInitialFormValues($userFormInputs);

var formIsDirty = ritsu.isFormDirty($userFormInputs); //This is false

$userFormInputs.val(51);//Value changed in input

var isFormDirtyNow = ritsu.isFormDirty($userFormInputs); //This is true
```

## .validate()
> returns a javascript `boolean`

### _.validate()_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

This signature does not accept any arguments.

### _.validate($selector)_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

**Parameter** : $selector <br>
**Type** : jQuery `Object` <br>
**Description** : A jQuery object containing form elements

### _.validate(element)_ [<sub><sup>added in v1.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.1.0)

**Parameter** : element <br>
**Type** : HTML `Element` <br>
**Description** : An object of the DOM.

### _.validate(elementArray)_ [<sub><sup>added in v1.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.1.0)

**Parameter** : elementArray <br>
**Type** : HTML Element `Array` <br>
**Description** : An object array / [].

### _.validate(cssSelector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : cssSelector <br>
**Type** : CSS `Selector` <br>
**Description** : A CSS element selector

### _.validate(`allOfTheAbove`, [messageCallback])_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : allOfTheAbove <br>
**Type** : Either a jQuery `Object`, HTML `Element`, HTML Element `Array`, or a CSS `Selector` <br>
**Description** : Whichever object the validate method takes in above besides undefined

**Parameter** : messageCallback <br>
**Type** : Function (HTML Elementelement, String errorMessage) <br>
**Description** : An optional javascript function that executes once for every element passed/selected in the first argument

---

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
document.querySelectorAll('input, textarea, select');
```
Otherwise it will use whatever object selector was passed into it.

> e.g. `$(#cool-form .numeric-input)` / `document.querySelector('input')` / `.class-name`.

If you pass in a container selector instead, ritsu.js will search for any inputs/textareas/selects within that container.

> e.g. `$('form')` / `document.querySelector('form')` / `#cool-form`

It will then loop through all the elements checking to see if they pass the appropriate validation using the validation classes described in the [Validation Rules](https://github.com/NYPD/ritsu.js/wiki/Validation-Rules) page. If an element does not pass validation ritsu.js will mark that element as invalid internally.

If a messageCallback function was passed in, ritsu.js will then take the current element it is processing and pass it to that function along with its error message **if** that element is invalid. If it is valid, `null` will be passed in for the errorMessage. For more information see the [configuration article.](https://github.com/NYPD/ritsu.js/wiki/Configuration#messageCallback-added-in-v120)

If no messageCallback was provided, ritsu.js will then call [markInvalidFields()](#markinvalidfields)  and/or [showErrorMessages()](#showerrormessages) depending on whether or not the `autoMarkInvalidFields` and `autoShowErrorMessages` from the [initialize()](#initialize) method are set to true or not.

A boolean is returned at the very end indicating whether **all** the elements were valid or invalid.

**Note:** At the moment only `input[type="text"]`, `select`, and `textarea` gets validated. New input types in HTML5 are not currently supported and checkboxes/radios are only validated to make sure they are selected/checked or not.

#### Example:
```html
<form id="user-form">
  <input class="numeric numeric-whole" type="text" value="Not a number">
</form>
```
```javascript
var $userForm = $('#user-form');

var validForm = ritsu.validate($userForm); // this is false
```

HTML after validation:
```html
<!-- the has-error class has been applied to the input since it did not
     pass validation and `autoMarkInvalidFields` was left to true -->
<form id="user-form">
  <input class="numeric numeric-whole has-error" type="text" value="Not a number">
</form>
```

## .markInvalidFields()
> returns the `ritsu` object itself

### _.markInvalidFields()_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

This signature does not accept any arguments.

### _.markInvalidFields($selector)_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

**Parameter** : $selector <br>
**Type** : jQuery `Object` <br>
**Description** : A jQuery object containing form elements

### _.markInvalidFields(element)_ [<sub><sup>added in v1.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.1.0)

**Parameter** : element <br>
**Type** : HTML `Element` <br>
**Description** : An object of the DOM.

### _.markInvalidFields(elementArray)_ [<sub><sup>added in v1.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.1.0)

**Parameter** : elementArray <br>
**Type** : HTML Element `Array` <br>
**Description** : An object array / [].

### _.markInvalidFields(cssSelector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : cssSelector <br>
**Type** : CSS `Selector` <br>
**Description** : A CSS element selector

---

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
document.querySelectorAll('input, textarea, select');
```
Otherwise it will use whatever object selector was passed into it.

> e.g. `$(#cool-form .numeric-input)` / `document.querySelector('input')` / `.class-name`.

If you pass in a container selector instead, ritsu.js will search for any inputs/textareas/selects within that container.

> e.g. `$('form')` / `document.querySelector('form')` / `#cool-form`

It will then loop through all the elements and either add or remove the `has-error` to each one depending on the results of the [.validate()](#validate) method.

Keep in mind that if you are using Bootstrap 3 in your project, to turn on the `useBootstrap3Stlying` flag in the [.initialize()](#initialize) method so the `has-error` class gets set at the `.form-group` element instead.

#### Example:
###### Non-Bootstrap
```html
<form id="user-form">
  <input class="numeric numeric-whole" type="text" value="Not a number">
</form>
```
```javascript
ritsu.initialize( {
  autoMarkInvalidFields: false
});

var $userForm = $('#user-form');
var validForm = ritsu.validate($userForm); // this is false

if(!validForm) ritsu.markInvalidFields($userForm);

```
HTML after validation:
```html
<!-- the has-error class has been applied to the input since it did not
     pass validation -->
<form id="user-form">
  <input class="numeric numeric-whole has-error" type="text" value="Not a number">
</form>
```

###### Using Bootstrap 3
```html
<form id="user-form">
  <div class="form-group">
    <label for="user-age">Age</label>
    <input class="numeric numeric-whole" id="user-age" type="text" value="Not a number">
  </div>
</form>
```
```javascript
ritsu.initialize( {
  useBootstrap3Stlying: true,
  autoMarkInvalidFields: false
});

var $userForm = $('#user-form');
var validForm = ritsu.validate($userForm); // this is false

if(!validForm) ritsu.markInvalidFields($userForm);

```
HTML after validation:
```html
<!-- the has-error class has been applied to the form-group since it did not
     pass validation -->
<form id="user-form">
  <div class="form-group has-error">
    <label for="user-age">Age</label>
    <input class="numeric numeric-whole" id="user-age" type="text" value="Not a number">
  </div>
</form>
```

## .showErrorMessages()
> returns the `ritsu` object itself

### _.showErrorMessages()_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

This signature does not accept any arguments.

### _.showErrorMessages($selector)_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

**Parameter** : $selector <br>
**Type** : jQuery `Object` <br>
**Description** : A jQuery object containing form elements

### _.showErrorMessages(element)_ [<sub><sup>added in v1.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.1.0)

**Parameter** : element <br>
**Type** : HTML `Element` <br>
**Description** : An object of the DOM.

### _.showErrorMessages(elementArray)_ [<sub><sup>added in v1.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.1.0)

**Parameter** : elementArray <br>
**Type** : HTML Element `Array` <br>
**Description** : An object array / [].

### _.showErrorMessages(cssSelector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : cssSelector <br>
**Type** : CSS `Selector` <br>
**Description** : A CSS element selector

### _.showErrorMessages(`allOfTheAbove`, [messageCallback])_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : allOfTheAbove <br>
**Type** : Either a jQuery `Object`, HTML `Element`, HTML Element `Array`, or a CSS `Selector` <br>
**Description** : Whichever object the validate method takes in above besides undefined

**Parameter** : messageCallback <br>
**Type** : Function (HTML Element element, String errorMessage) <br>
**Description** : An optional javascript function that executes once for every element passed/selected in the first argument

---

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
document.querySelectorAll('input, textarea, select');;
```
Otherwise it will use whatever object selector was passed into it.

> e.g. `$(#cool-form .numeric-input)` / `document.querySelector('input')` / `.class-name`.

If you pass in a container selector instead, ritsu.js will search for any inputs/textareas/selects within that container.

> e.g. `$('form')` / `document.querySelector('form')` / `#cool-form`

If a messageCallback function was passed in, ritsu.js will then take the current element it is processing and pass it to that function along with its error message **if** that element it ivalid. If it is valid, `null` will be passed in for the errorMessage. For more information see the [configuration article.](https://github.com/NYPD/ritsu.js/wiki/Configuration#messageCallback-added-in-v120)

If no messageCallback was provided, it will loop through all the elements appending or removing an error message to each element depending on the results of the [.validate()](#validate) method.

If not using Bootstrap 3, the error message will be appended to the closest `.error-label-container` parent as a `<label>`. If there is no `.error-label-container` parent, then the immediate parent of the element is selected instead. This label will have a `for=""` atrribute if the element contains a `id=""` attribute.

Keep in mind that if you are using Bootstrap 3 in your project, to turn on the `useBootstrap3Stlying` flag in the [.initialize()](#initialize) method a `.help-block` span gets appended instead.

#### Example:
###### Non-Bootstrap
```html
<form id="user-form">
  <input class="numeric numeric-whole" type="text" value="Not a number">
</form>
```
```javascript
var $userForm = $('#user-form');
var validForm = ritsu.validate($userForm); // this is false

if(!validForm) ritsu.showErrorMessages($userForm);

```
HTML after validation:
```html
<!-- the has-error class has been applied to the input since it did not
     pass validation -->
<form id="user-form">
  <input class="numeric numeric-whole has-error" type="text" value="Not a number">
  <label class="error-label">Please enter a whole number.</label>
</form>
```

###### Using Bootstrap 3
```html
<form id="user-form">
  <div class="form-group">
    <label for="user-age">Age</label>
    <input class="numeric numeric-whole" id="user-age" type="text" value="Not a number">
  </div>
</form>
```
```javascript
ritsu.initialize( {
  useBootstrap3Stlying: true
});

var $userForm = $('#user-form');
var validForm = ritsu.validate($userForm); // this is false

if(!validForm) ritsu.showErrorMessages($userForm);

```
HTML after validation:
```html
<!-- the has-error class has been applied to the form-group since it did not
     pass validation -->
<form id="user-form">
  <div class="form-group has-error">
    <label for="user-age">Age</label>
    <input class="numeric numeric-whole" id="user-age" type="text" value="Not a number">
    <span id="helpBlock" class="help-block">Please enter a whole number.</span>
  </div>
</form>
```

## .getErrorMessage()
> returns the `String` error message string for the particular element

### _.getErrorMessage($selector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : $selector <br>
**Type** : jQuery `Object` <br>
**Description** : A jQuery object containing form elements

### _.getErrorMessage(element)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : element <br>
**Type** : HTML `Element` <br>
**Description** : An object of the DOM.

### _.getErrorMessage(elementArray)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : elementArray <br>
**Type** : HTML Element `Array` <br>
**Description** : An object array / [].

### _.getErrorMessage(cssSelector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : element <br>
**Type** : CSS `Selector` <br>
**Description** : A CSS element selector

This method is used to retrieve the error message of a particular form input based on its rule css classes. If no parameters are passed in an exception will be thrown.

Keep in mind this is the singular error message retrieval, meaning that if the parameter you passed in results in multiple form inputs found, ritsu.js will blissfully ignore all but the first input it finds.

#### Example:
```javascript
var coolInput = document.getElementByID('cool-input');
var errorMessage = ritsu.getErrorMessage(coolInput);

console.log(errorMessage);
```

## .getErrorMessages()
> returns an `Array` of `String` error messages for the particular element

### _.getErrorMessages($selector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : $selector <br>
**Type** : jQuery `Object` <br>
**Description** : A jQuery object containing form elements

### _.getErrorMessages(element)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : element <br>
**Type** : HTML `Element` <br>
**Description** : An object of the DOM.

### _.getErrorMessages(elementArray)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : elementArray <br>
**Type** : HTML Element `Array` <br>
**Description** : An object array / [].

### _.getErrorMessages(cssSelector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : cssSelector <br>
**Type** : CSS `Selector` <br>
**Description** : A CSS element selector

This method is used to retrieve an array of error messages for a set of form inputs based on its rule css classes. When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
document.querySelectorAll('input, textarea, select');;
```
Otherwise it will use whatever object selector was passed into it.

> e.g. `$(#cool-form .numeric-input)` / `document.querySelector('input')` / `.class-name`.

If you pass in a container selector instead, ritsu.js will search for any inputs/textareas/selects within that container.

> e.g. `$('form')` / `document.querySelector('form')` / `#cool-form`

#### Example:
```javascript
var form = document.querySelector('form');
var errorMessages = ritsu.getErrorMessages(form);

errorMessages.forEach(function(errorMessage) {
    console.log(errorMessage);
});

```

## .getErrorMessagesAsMap()
> returns an `Object` with `HTML Element` properties containing the `String` error messages (key / value pairs).

### _.getErrorMessagesAsMap($selector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : $selector <br>
**Type** : jQuery `Object` <br>
**Description** : A jQuery object containing form elements

### _.getErrorMessagesAsMap(element)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : element <br>
**Type** : HTML `Element` <br>
**Description** : An object of the DOM.

### _.getErrorMessagesAsMap(elementArray)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : elementArray <br>
**Type** : HTML Element `Array` <br>
**Description** : An object array / [].

### _.getErrorMessagesAsMap(cssSelector)_ [<sub><sup>added in v1.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)

**Parameter** : cssSelector <br>
**Type** : CSS `Selector` <br>
**Description** : A CSS element selector

This method is used to retrieve a map like object of error messages. The properties/keys of the object are the HTML form input elements itself and the values are the error messagesbased on the inputs rule css classes. When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
document.querySelectorAll('input, textarea, select');;
```
Otherwise it will use whatever object selector was passed into it.

> e.g. `$(#cool-form .numeric-input)` / `document.querySelector('input')` / `.class-name`.

If you pass in a container selector instead, ritsu.js will search for any inputs/textareas/selects within that container.

> e.g. `$('form')` / `document.querySelector('form')` / `#cool-form`

#### Example:
```javascript

var alphaInput = document.querySelector('#alpha-input');
var numericInput = document.querySelector('#numeric-input');

var inputErrorMessageMap = ritsu.getErrorMessages([alphaInput, numericInput]);

alphaInput.parentNode.querySelector('span').innerHTML(inputErrorMessageMap[alphaInput]);

numericInput.parentNode.querySelector('span').innerHTML(inputErrorMessageMap[alphaInput]);

```

# rules API
The rules API gives you access and control to the rules storage that is used in validation. Simply access this API by calling `ritsu.rules` in your JavaScript code.

## .addValidationRule()
> void method.

### _.addValidationRule(ruleType, ruleClass, validationFunction, [errorMessage])_ [<sub><sup>added in v0.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)

**Parameter** : ruleType <br>
**Type** : `String` with a value of `"alpha"` or `"numeric"`<br>
**Description** : Rule type identifier to determine validation behavior.

**Parameter** : ruleClass <br>
**Type** : `String` <br>
**Description** : A string identifier for the rule to be added or updated

**Parameter** : validationFunction <br>
**Type** : `function` with a return type of `Boolean` <br>
**Description** : a function taking in the `element` to be validated as a parameter. It then returns a boolean stating if the element is valid (`true`) or invalid (`false`).

**Parameter** : errorMessage <br>
**Type** : `String` <br>
**Description** : A string error message to display if an element fails this rule

### _.addValidationRule(ruleType, ruleClass, validationFunction, [errorMessageFunction])_ [<sub><sup>added in v0.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)

**Parameter** : ruleType <br>
**Type** : `String` with a value of `"alpha"` or `"numeric"`<br>
**Description** : Rule type identifier to determine validation behavior.

**Parameter** : ruleClass <br>
**Type** : `String` <br>
**Description** : A string identifier for the rule to be added or updated

**Parameter** : validationFunction <br>
**Type** : `function` with a return type of `Boolean` <br>
**Description** : a function taking in the `element` to be validated as a parameter. It then returns a boolean stating if the element is valid (`true`) or invalid (`false`).

**Parameter** : errorMessageFunction <br>
**Type** : `function` <br>
**Description** : A `function` that takes in the HTML element that failed this rule as a parameter and return a `string` error message.  

### _.addValidationRule(rule)_ [<sub><sup>added in v0.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)

**Parameter** : rule <br>
**Type** : [`ValidationRule`](https://github.com/NYPD/ritsu.js/wiki/Types#validationrule) <br>
**Description** : A single [ValidationRule](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules) object

### _.addValidationRule(rules)_ [<sub><sup>added in v0.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)

**Parameter** : rules <br>
**Type** : `Array` <br>
**Description** : An array of [ValidationRule](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules) objects

Ideally the default rules in ritsu.js should be able to cover most validation scenarios. However, if the need for a custom validation arises, the `.addValidationRule()` method will allow you to add an additional rule(s) to be used during the main `ritsu.validate()` operation. If there is a few one-off inputs that need a particular validation rule or a particular rule error message, consider using the global validation rule input attributes `pattern`and `data-error-message`. More info on those attributes can be found [here.](https://github.com/NYPD/ritsu.js/wiki/Validation-Rules#general-info)

Note: When trying to add a new rule but the `ruleClass` identifier already  exists in ritsu.js, ritsu.js will simply overwrite that rule with whatever you you passed in.

Note 2: When adding a validation rule, regardless of which method type you use, keep in mind that `errorMessage` / `errorMessageFunction` is optional, even  when passing a single [ValidationRule](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules) object or an array of them (click on the link for more info).

#### Example:
###### Adding A Single ValidationRule:

```javascript

var sillyValidationFunction = function(element) {return true};

/*
 * Adding a new rule that will validate all input elements with a "numeric-silly"
 * class and simply mark them as valid since we are passing in a silly function.
 *
 * This rule would return a default error message of "Invalid value" since we did not
 * provide an errorMessage or errorMessageFunction
 */
ritsu.rules.addValidationRule("numeric", "numeric-silly", sillyValidationFunction);

/*
 * Update the existing standard "numeric-whole" ValidationRule that comes by default in
 * ritsu.js to make it use our silly validation function we wrote instead
 *
 * This rule would return the error message of "Cool beans"
 */
ritsu.rules.addValidationRule("numeric", "numeric-whole", sillyValidationFunction, "Cool beans");

/*
 * Create a new rule object literal to validate all inputs with a class of "numeric-silly".
 * If it fails validation, the error message of "Too silly" will be displayed when applicable.
 */
var newRule = {rule**Type** : "numeric", ruleClass: "numeric-silly", validationFunction: sillyValidationFunction, errorMessage: "Too silly"};
ritsu.rules.addValidationRule(newRule);

```

###### Adding Multiple ValidationRules:
```javascript

var sillyValidationFunction = function(element) {return true};

ritsu.rules.addValidationRule([
  {rule**Type** : "numeric", ruleClass: "numeric-silly", validationFunction: sillyValidationFunction}, //add rule
  {rule**Type** : "numeric", ruleClass: "numeric-silly2", validationFunction: sillyValidationFunction}, //add rule
   //update rule since "numeric-whole" already exists
  {rule**Type** : "numeric", ruleClass: "numeric-whole", validationFunction: sillyValidationFunction}
]);

```

## .getRuleByRuleClass()
> returns a [`ValidationRule`](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules)

### _.getRuleByRuleClass(ruleClass)_ [<sub><sup>added in v0.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)

**Parameter** : ruleClass <br>
**Type** : `String` <br>
**Description** : Returns the [`ValidationRule`](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules) found in the current set of validation rules using the `ruleClass` property. If no valdiation rule is found it returns `null`.

### _.getRuleByRuleClass(ruleClasses)_ [<sub><sup>added in v0.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)

**Parameter** : ruleClass <br>
**Type** : `Array` of `strings` <br>
**Description** : Returns the **first** [`ValidationRule`](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules) found in the current set of validation rules using the `ruleClass` property. If no valdiation rule is found it returns `null`.

When calling this method with an `array` of html classes, **the first rule match** it finds will be returned, not all the rules that match. This is provided as a helper method when you want to pass all of the input's HTML classes rather than parse it out. Otherwise this method simply finds and returns the validation rule that is currently active in ritsu.js.

#### Example:
```javascript
var numericWholeRule = ritsu.rules.getRuleByRuleClass('numeric-whole');

var elementClassString = element.getAttribute('class');
var elementClasses = elementClassString.split(' '); //Not null safe

var elementRule = ritsu.rules.getRuleByRuleClass(elementClasses);
```
