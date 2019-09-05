By itself ritsu.js is set up with some default configuration, meaning it's good to go from the get-go. It uses the module-pattern to create sort of a "Singleton" that can be used anywhere throughout the application. If you need change any of the defaults, feel free to call the `ritsu.initialize(options....);` to change whatever you want. If you would like to reset ritsu.js back to the original defaults, just call call the `initialize` method by passing and empty object like so:

``` javascript

//Change defaults
ritsu.initialize({
  useBootstrap3Stlying: true,
  autoShowErrorMessages: true
});

//Reset to original defaults
ritsu.initialize({});

```

## Options

### useBootstrap3Stlying <sub><sup>Since: [v0.1.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)</sup></sub>

- type: `Boolean`
- default: `false`

Specify whether ritsu.js should add error classes and messages directly to the invalid input or to the closest bootstrap 3 form group.

For example, suppose a 'numeric-whole' input was invalid:

**With Bootstrap 3 styling**:

``` HTML
<div class="form-group has-error">
  <label class="control-label" for="invalid-input">Invalid Input</label>
  <input type="text" class="form-control numeric numeric-whole" id="invalid-input">
  <span class="help-block">Please enter a whole number</span>
</div>
```

**Without Bootstrap 3 styling**:

``` HTML
<label for="invalid-input">Invalid Input</label>
<input type="text" class="numeric numeric-whole has-error" id="invalid-input">
<label class="error-label" for="invalid-input">Please enter a whole number</label>
```

The 'has-error' class is placed at different locations in the HTML and the optional error message is either appended as a `help-block` span or a `error-label` label.

### useBootstrap4Stlying <sub><sup>Since: [v1.5.0](https://github.com/NYPD/ritsu.js/releases/tag/v1.5.0)</sup></sub>

- type: `Boolean`
- default: `false`

Specify whether ritsu.js should add error classes and messages directly to the invalid input or to the closest bootstrap 4 form group.

For example, suppose a 'numeric-whole' input was invalid:

**With Bootstrap 4 styling**:

``` HTML
<div class="form-group has-error">
  <label class="control-label" for="invalid-input">Invalid Input</label>
  <input type="text" class="form-control numeric numeric-whole is-invalid" id="invalid-input">
  <small class="invalid-feedback">Please enter a whole number</small>
</div>
```

**Without Bootstrap 4 styling**:

``` HTML
<label for="invalid-input">Invalid Input</label>
<input type="text" class="numeric numeric-whole has-error" id="invalid-input">
<label class="error-label" for="invalid-input">Please enter a whole number</label>
```

The `<small>` element is always placed right after the input. Bootstrap 4 changed quite a bit compared to Bootstrap 3 regarding forms causing ritsu.js to not be able to re-use exisiting form helper text like in Bootstrap 3. 

Bootstrap 4 also introduced support the Validation api. At the moment ritsu.js does not support this feature automatically. Custom validation handlers will need to be written.

### autoMarkInvalidFields <sub><sup>Since: [v0.1.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)</sup></sub>

- type: `Boolean`
- default: `true`

When calling the `ritsu.validate()` method, invalid input fields will have the `has-error` class automatically applied to it or the parent form-group if using `useBootstrap3Stlying: true`. If set to false nothing will be marked and will have to be called manually using `ritsu.markInvalidFields()`

### autoShowErrorMessages <sub><sup>Since: [v0.1.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)</sup></sub>

- type: `Boolean`
- default: `false`

When calling the `ritsu.validate()` method, invalid input fields will have an error message automatically applied to it if set to true. By default it is set to false, meaning the `ritsu.showErrorMessages()` method will have to be called manually.

### validationRules <sub><sup>Since: [v0.2.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)</sup></sub>

- type: `Array` of [`ValidationRule`](https://github.com/NYPD/ritsu.js/wiki/Types#validationrule)s
- default: `undefined`

When initializing ritsu.js you have the option of adding additional validation rules or overwriting the standard [validation rules](https://github.com/NYPD/ritsu.js/wiki/Validation-Rules) provided. See the [ValidationRule type](https://github.com/NYPD/ritsu.js/wiki/Types#validationrule) section for more information.

### messageCallback <sub><sup>Since: [v1.2.0](https://github.com/NYPD/ritsu.js/releases/tag/v1.2.0)</sup></sub>

- type: `function`
- parameters: `(element, errorMessage)`
- parameter types: `(HTML Element, String)`
- default: `null`

This is a function that is used when `ritsu.validate()` or `ritsu.showErrorMessages()` execute. When those methods execute a check will be made if a custom messageCallback was provided and if so, it will loop through all the elements associated with those calls and call the messageCallback function with each element and its associated error messege. If there is **no error** for the particular element, `null` will be returned for the errorMessage.

## Example Configurations

### Default Configuration

``` javascript
//We don't need no default configuration - Pink Floyd
```

### Bootstrap 3 Styling and Auto Error Messages

``` javascript
ritsu.initialize({
  useBootstrap3Stlying: true,
  autoShowErrorMessages: true
});
```

### New validation rules

``` javascript

var oddValidation = function(element) {return true};
var evenValidation = function(element) {return true};
var newNumericWholeValidation = function(element) {return true};

ritsu.initialize({
  validationRules: [
    {ruleType: "numeric", ruleClass: "numeric-odd", validationFunction: oddValidation, errorMessage: 'Needs to be odd'},
    {ruleType: "numeric", ruleClass: "numeric-even", validationFunction: evenValidation, errorMessage: 'Needs to be even'},
    //overwrite this rule with our new validation
    //This rule will get a default error message of "Invalid value"
    {ruleType: "numeric", ruleClass: "numeric-whole", validationFunction: newNumericWholeValidation}
  ]
});
```

### Custom Message Callback

``` javascript

ritsu.initialize({
  messageCallback: function(element, errorMessage) {
    var errorDiv = element.parentNode.querySelector('.error-div');
    var invalidElement = errorMessage !== null;
    errorDiv.innerHTML = invalidElement? errorMessage: '';
  }
});
```