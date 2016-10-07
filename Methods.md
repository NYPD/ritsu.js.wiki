# .initialize()
> returns the `ritsu` object itself

### _.initialize(options)_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)
**Parameter:** options <br>
**Type:** Plain javascript `Object` <br>
**Description:** A set of key/value pairs that configure ritsu.js

For more information check out the [Configuration](https://github.com/NYPD/ritsu.js/wiki/Configuration) page.

### Example:
```javascript
ritsu.initialize({
  useBootstrap3Stlying: true,
  autoMarkInvalidFields: false,
  autoShowErrorMessages: true
});
```

# .storeInitialFormValues()
> returns the `ritsu` object itself

### _.storeInitialFormValues()_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

This signature does not accept any arguments.

### _.storeInitialFormValues($selector)_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

**Parameter:** $selector <br>
**Type:** jQuery/zepto `Object` <br>
**Description:** A jQuery object containing form elements

---

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
$('input, textarea, select')
```
Otherwise it will use whatever jQuery/zepto object selector was passed into it. e.g. `$(#cool-form .numeric-input)`. If you pass in a container selector instead, e.g. `$('form')`, ritsu.js will search for any inputs/textareas/selects within that container.

It will then loop through all the elements to store all the current values of the particular element. If the element is of `type="radio"` or `type="checkbox"`, ritsu.js will store the current state of it (if it currently selected/checked). If the input is of `type="file"` it insteads stores a simple file hash of `file name + file size + file last modified`.

For example: `"cool-beans.png15231474375802413"`

So the above example is a file name of "cool-beans.png" with a size of 1523 bytes and UNIX epoch timestamp of 1474375802413 milliseconds. If there is no file attached to the file input the file has will simple be `""`. To make sure this initial value for a file input matches at later time, make sure you set up the `data-simple-file-hash` attribute as described in the [.isFormDirty()](https://github.com/NYPD/ritsu.js/wiki/Methods#isFormDirty) method. It is possible for two completely different files two have the same simple file hash though unlikely. This solution was chosen to not have to mess around with the actual bits and bytes of the file.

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

# .isFormDirty()
> returns a javascript `boolean`

### _.isFormDirty()_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

This signature does not accept any arguments.

### _.isFormDirty($selector)_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

**Parameter:** $selector <br>
**Type:** jQuery/zepto `Object` <br>
**Description:** A jQuery object containing form elements

---

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
$('input, textarea, select')
```
Otherwise it will use whatever jQuery/zepto object selector was passed into it. e.g. `$(#cool-form .numeric-input)`. If you pass in a container selector instead, e.g. `$('form')`, ritsu.js will search for any inputs/textareas/selects within that container.

It will then loop through all the elements checking its current value to the value previously stores using the [.storeInitialFormValues()](https://github.com/NYPD/ritsu.js/wiki/Methods#storeInitialFormValues). Remember to call that method at least once prior to calling this one or else you will get false positives. For more information on how certain types of inputs are stored see the [.storeInitialFormValues()](https://github.com/NYPD/ritsu.js/wiki/Methods#storeInitialFormValues) method.

An extra step must potentially be done when comparing inputs of `type="file"`. If you have a form where users get to edit previously uploaded files, you will need to give that particular file input a data attribute of `data-simple-file-hash`. The value of that attribute will have to be a String hash of `file name + file size + file last modified`.

* file name
  * Name of the file along with the extension e.g. "cool-beans.png"
* file size
  * The size of the file in bytes
* file last modified
  * The UNIX epoch timestamp of when the file was last modified

Failure to provide this data attribute in this particular scenario will result in ritsu.js flagging this input as dirty when in reality it might have never changed.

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

var formIsDirty = ritsu.isFormDirty($userFormInputs); //This is false

$userFormInputs.val(51);//Value changed in input

var isFormDirtyNow = ritsu.isFormDirty($userFormInputs); //This is true
```

# .validate()
> returns a javascript `boolean`

### _.validate()_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

This signature does not accept any arguments.

### _.validate($selector)_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

**Parameter:** $selector <br>
**Type:** jQuery/zepto `Object` <br>
**Description:** A jQuery object containing form elements

---

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
$('input, textarea, select')
```
Otherwise it will use whatever jQuery/zepto object selector was passed into it. e.g. `$(#cool-form .numeric-input)`. If you pass in a container selector instead, e.g. `$('form')`, ritsu.js will search for any inputs/textareas/selects within that container.

It will then loop through all the elements checking to see if they pass the appropriate validation using the validation classes descibed in the [Validation Rules](https://github.com/NYPD/ritsu.js/wiki/Validation-Rules) page. If an element does not pass validation ritsu.js will mark that element as invalid internally. After all the elements run through validation, ritsu.js will then call [markInvalidFields()](https://github.com/NYPD/ritsu.js/wiki/Methods#markInvalidFields)  and/or [showErrorMessages()](https://github.com/NYPD/ritsu.js/wiki/Methods#showErrorMessages) depending on whether or not the `autoMarkInvalidFields` and `autoShowErrorMessages` from the [initialize()](https://github.com/NYPD/ritsu.js/wiki/Methods#initialize) method are set to true or not.

A boolean is returned at the very end indicating if whether the **all** the elements were valid or not.

**Note:** At the moment only `input[type="text"]`, `select`, and `textarea` gets validated. New input types in HTML are not currently supported and checkboxes/radios are not validated to make sure they are selected/checked or not.

### Example:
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

# .markInvalidFields()
> returns the `ritsu` object itself

### _.markInvalidFields()_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

This signature does not accept any arguments.

### _.markInvalidFields($selector)_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

**Parameter:** $selector <br>
**Type:** jQuery/zepto `Object` <br>
**Description:** A jQuery object containing form elements

---

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
$('input, textarea, select')
```
Otherwise it will use whatever jQuery/zepto object selector was passed into it. e.g. `$(#cool-form .numeric-input)`. If you pass in a container selector instead, e.g. `$('form')`, ritsu.js will search for any inputs/textareas/selects within that container.

It will then loop through all the elements and either add or remove the `has-error` to each one depending on the results of the [.validate()](https://github.com/NYPD/ritsu.js/wiki/Methods#validate) method.

Keep in mind that if you are using Bootstrap 3 in your project, to turn on the `useBootstrap3Stlying` flag in the [.initialize()](https://github.com/NYPD/ritsu.js/wiki/Methods#initialize) method so the `has-error` class gets set at the `.form-group` element instead.

### Example:
#### Non-Bootstrap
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

if(!invalidForm) ritsu.markInvalidFields($userForm);

```
HTML after validation:
```html
<!-- the has-error class has been applied to the input since it did not
     pass validation -->
<form id="user-form">
  <input class="numeric numeric-whole has-error" type="text" value="Not a number">
</form>
```

#### Using Bootstrap 3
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

if(!invalidForm) ritsu.markInvalidFields($userForm);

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

# .showErrorMessages()
> returns the `ritsu` object itself

### _.showErrorMessages()_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

This signature does not accept any arguments.

### _.showErrorMessages($selector)_ [<sub><sup>added in v0.1.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

**Parameter:** $selector <br>
**Type:** jQuery/zepto `Object` <br>
**Description:** A jQuery object containing form elements

---

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
$('input, textarea, select');
```
Otherwise it will use whatever jQuery/zepto object selector was passed into it. e.g. `$(#cool-form .numeric-input)`. If you pass in a container selector instead, e.g. `$('form')`, ritsu.js will search for any inputs/textareas/selects within that container.

It will then loop through all the elements appending an error message to each element depending on the results of the [.validate()](https://github.com/NYPD/ritsu.js/wiki/Methods#validate) method.

If not using Bootstrap 3, the error message will be appended to the closest `.error-label-container` parent as a `<label>`. If there is no `.error-label-container` parent, then the immediate parent of the element is selected instead. This label will have a `for=""` atrribute if the element contains a `id=""` attribute.

Keep in mind that if you are using Bootstrap 3 in your project, to turn on the `useBootstrap3Stlying` flag in the [.initialize()](https://github.com/NYPD/ritsu.js/wiki/Methods#initialize) method a `.help-block` span gets appended instead.

### Example:
#### Non-Bootstrap
```html
<form id="user-form">
  <input class="numeric numeric-whole" type="text" value="Not a number">
</form>
```
```javascript
var $userForm = $('#user-form');
var validForm = ritsu.validate($userForm); // this is false

if(!invalidForm) ritsu.showErrorMessages($userForm);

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

#### Using Bootstrap 3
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

if(!invalidForm) ritsu.showErrorMessages($userForm);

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
# .addValidationRule()
> returns the `ritsu` object itself

### _.addValidationRule(ruleClass, validationFunction [, ruleType])_ [<sub><sup>added in v0.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)

**Parameter:** ruleClass <br>
**Type:** `String` <br>
**Description:** A string identifier for the rule to be added or updated

**Parameter:** validationFunction <br>
**Type:** `function` with a return type of `Boolean` <br>
**Description:** a function taking in the `element` to be validated as a parameter. It then returns a boolean stating if the element is valid (`true`) or invalid (`false`).

**Parameter:** ruleType <br>
**Type:** `String` with a value of `"alpha"` or `"numeric"`<br>
**Description:** Rule type identifier to determine validation behavior.

### _.addValidationRule(rules)_ [<sub><sup>added in v0.2.0</sup></sub>](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)

**Parameter:** rules <br>
**Type:** `Array` <br>
**Description:** An array of [ValidationRule](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules) objects

When adding a new rule, you can either a add a single rule using `ritsu.addValidationRule(ruleClass, validationFunction [, ruleType])` or add many rules at a time using `ritsu.addValidationRule(rules)`. These two methods can also update existing rules based on whether or not the `ruleClass` already exists as a rule in ritsu.js. Keep in mind if you are overwriting a rule in either method, there is no need to specify the `ruleType` identifier. The `ruleType` is only needed to add new rules.

In the `.addValidationRule(rules)` method, you can add and update rules together at the same time within the `Array` passed in.

### Example:
#### Adding A Single ValidationRule:

```javascript

var sillyValidationFunction = function(element) {return true};

/*
 * Adding a new rule that will validate all input elements with a "numeric-silly"
 * class and simply mark them as valid since we are passing in a silly function
 */
ritsu.addValidationRule("numeric-silly", sillyValidationFunction, "numeric");

/*
 * Update the existing standard "numeric-whole" ValidationRule that comes by default in
 * ritsu.js to make it use our silly validation function we wrote instead when validating
 * an input element with the "numeric-whole" class.
 */
ritsu.addValidationRule("numeric-whole", sillyValidationFunction);
```

#### Adding Multiple ValidationRules:
```javascript

var sillyValidationFunction = function(element) {return true};

ritsu.addValidationRule([
  {ruleClass: "numeric-silly", validationFunction: sillyValidationFunction, ruleType: "numeric"}, //add rule
  {ruleClass: "numeric-silly2", validationFunction: sillyValidationFunction, ruleType: "numeric"}, //add rule
  {ruleClass: "numeric-whole", validationFunction: sillyValidationFunction}, //update rule
]);

```
