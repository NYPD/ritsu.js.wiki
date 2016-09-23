There are various default validation set up in ritsu.js. All validation is done by testing the element's value depending on its validation class against a regular expression with the exception of the `min` and `max` attributes for numeric inputs.

If an element does not contain any validation classes, it will **not be** validated when calling the [.validate()](https://github.com/NYPD/ritsu.js/wiki/Methods#validate) method.

Validation classes is separated out into two different groups: `alpha` and `numeric`.
