There are various default validation set up in ritsu.js. All validation is done by testing the element's value depending on its validation class against a regular expression with the exception of the `min` and `max` attributes for numeric inputs.

If an element does not contain any validation classes, it will **not be** validated when calling the [.validate()](https://github.com/NYPD/ritsu.js/wiki/Methods#validate) method.

To specify a validation rule to be run against a particular element, two HTML classes must be added: `group` and `group-rule`.

For example:
```html
<input class="numeric numeric-whole" type="text"/>
```

Validation classes are separated out into two different groups: `alpha` and `numeric`. To specify which validation rules to apply see the various rules below.

# Alpha Validation

## Zip code
**Group Class:** <br>
`alpha` <br>
**Group Rule Class:** <br>
`alpha-zip` <br>
**Regex:** <br>
`/(^\d{5}([\s-]?\d{4})?$)|(^[ABCEGHJKLMNPRSTVXY]{1}\d{1}[A-Z]{1} ?\d{1}[A-Z]{1}\d{1}$)/` <br>
**Description:** <br>
Matches all Canadian or American postal codes with different formats. For USA it is: any 5 digits followed optionally by an optional space or dash or empty string and any 4 digits after the optional space or dash. For Canada it is: certain capital letters (only one), any digit (only one), any capital letter (only one), optional space, any digit (only one), any capitol letter (only one), and and digit (only one). <br>
**Examples:** <br>
 19608 | 19608-8911 | A9C1A1 | A9C 1A1

## Alpha only
**Group Class:** <br>
 `alpha` <br>
**Group Rule Class:** <br>
 `alpha-only` <br>
**Regex:** <br>
 `/^([A-Za-z\s\.\-])+$/` <br>
**Description:** <br>
 Any case insensitive Roman character with periods, dashes, and spaces. <br>
**Example:** <br>
 cool | cool-beans | cool beans | mr. beans

 ## Alpha numeric
 **Group Class:** <br>
  `alpha` <br>
 **Group Rule Class:** <br>
  `alpha-numeric` <br>
 **Regex:** <br>
  `/^([a-zA-Z0-9]+)$/` <br>
 **Description:** <br>
  Any case insensitive Roman character and digit. <br>
 **Example:** <br>
  Cool | C00l | 1337 sp34k

  # Numeric Validation
  For all numeric elements, specifying `min` and `max` HTML attributes will add additional validation to that element. ritsu.js will first run the regex expression against the element's value and if passes the regex it will then check if the elements numerical value is valid with the given `min` and/or `max` HTML attributes.

  ## Numeric whole
  **Group Class:** <br>
   `numeric` <br>
  **Group Rule Class:** <br>
   `numeric-whole` <br>
  **Regex:** <br>
   ` /^[-]?(([\d]{1,3}(,{1}[\d]{3})*)|[\d]+)$/` <br>
  **Description:** <br>
   A negative or non negative number with optional thousands commas. <br>
  **Example:** <br>
   54 | -54 | -54,000 | 54000
