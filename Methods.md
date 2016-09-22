# .initialize()
> returns the `ritsu` object itself

### _.initialize(options)_ [v0.1.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0) 

**Parameter:** options <br>
**Type:** Plain javascript Object <br>
**Description:** A set of key/value pairs that configure ritsu.js

For more information check out the [Configuration](https://github.com/NYPD/ritsu.js/wiki/Configuration) page.

# .storeInitialFormValues()
> returns the `ritsu` object itself

### _.storeInitialFormValues()_ [v0.1.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0) 

This signature does not accept any arguments.

### _.storeInitialFormValues($selector)_ [v0.1.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

**Parameter:** $selector <br>
**Type:** jQuery/zepto object <br>
**Description:** A jQuery object containing form elements

---

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using:
```javascript
$('input, textarea, select')
```
Otherwise it will use whatever jQuery/zepto object selector was passed into it. e.g. `$(#cool-form .numeric-input)`.

It will then loop through all the elements to store all the current values of the particular element. If the element is of `type="radio"` or `type="checkbox"`, ritsu.js will store the current state of it (if it currently selected/checked). If the input is of `type="file"` it insteads stores a simple file hash of `file name + file size + file last modified`. 

For example: `"cool-beans.png15231474375802413"`

So the above example is a file name of "cool-beans.png" with a size of 1523 bytes and UNIX epoch timestamp of 1474375802413 milliseconds. If there is no file attached to the file input the file has will simple be `""`. To make sure this initial value for a file input matches at later time, make sure you set up the `data-simple-file-hash` attribute as described in the [.isFormDirty()](https://github.com/NYPD/ritsu.js/wiki/Methods#isFormDirty) method. It is possible for two completely different files two have the same simple file hash though unlikely. This solution was chosen to not have to mess around with the actual bits and bytes of the file.

# .isFormDirty()
> returns a javascript `boolean`

### _.isFormDirty()_ [v0.1.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

This signature does not accept any arguments.

### _.isFormDirty($selector)_ [v0.1.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0)

**Parameter:** $selector <br>
**Type:** jQuery/zepto object <br>
**Description:** A jQuery object containing form elements

---
