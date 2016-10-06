By itself ritsu.js is set up with some default configuration, meaning it's good to go from the get-go. It uses the module-pattern to create sort of a "Singleton" that can be used anywhere throughout the application. If you need change any of the defaults, feel free to call the `ritsu.initialize(options....);` to change whatever you want.

## Options
### useBootstrap3Stlying
* default: `false`

Specify whether ritsu.js should add error classes and messages directly to the invalid input or to the closest bootstrap 3 form group.

For example, suppose a 'numeric-whole' input was invalid:

##### With Bootstrap 3 styling
``` HTML
<div class="form-group has-error">
  <label class="control-label" for="invalid-input">Invalid Input</label>
  <input type="text" class="form-control numeric numeric-whole" id="invalid-input">
  <span class="help-block">Please enter a whole number</span>
</div>
```
##### Without Bootstrap 3 styling
``` HTML
<label for="invalid-input">Invalid Input</label>
<input type="text" class="numeric numeric-whole has-error" id="invalid-input">
<label class="error-label" for="invalid-input">Please enter a whole number</label>
```

The 'has-error' class is placed at different locations in the HTML and the optional error message is either appended as a `help-block` span or a `error-label` label.

### autoMarkInvalidFields
* default: `true`

When calling the `ritsu.validate()` method, invalid input fields will have the `has-error` class automatically applied to it or the parent form-group if using `useBootstrap3Stlying: true`. If set to false nothing will be marked and will have to be called manually using `ritsu.markInvalidFields()`

### autoShowErrorMessages
* default: `false`

When calling the `ritsu.validate()` method, invalid input fields will have an error message automatically applied to it if set to true. By default it is set to false, meaning the `ritsu.showErrorMessages()` method will have to be called manually.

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

