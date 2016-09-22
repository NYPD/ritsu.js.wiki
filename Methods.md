# .initialize()

### _.initialize(options)_ [v0.1.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0) 

**Parameter:** options <br>
**Type:** Plain javascript Object <br>
**Description:** A set of key/value pairs that configure ritsu.js.

For more information check out the [Configuration](https://github.com/NYPD/ritsu.js/wiki/Configuration) page.

# .storeInitialFormValues()

### _.storeInitialFormValues()_ [v0.1.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0) 

This signature does not accept any arguments.

When called without any arguments, ritsu.js by default selects all inputs, textareas, and selects in the current frame using: `$('input, textarea, select')`.

### _.storeInitialFormValues($selector)_ [v0.1.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0) 

| Parameter | Type            | Description                                         |
| --------- | --------------- | --------------------------------------------------- |
| $selector | jQuery object   | A jQuery object containing form elements            |  
   
