# General Info

There are various default validation rules set up in ritsu.js. All validation is done by testing the element's value against a particular validation rule. When a `optional` HTML class is defined on a element, no validation will occur **if and only if** it has no value or an `""` (empty string).

To specify a validation rule to be run against a particular element, two HTML classes must be added: `rule-type` and `rule-name`.

For example:

```html
<input class="numeric numeric-whole" type="text"/>
```

`numeric` is the rule type and `numeric-whole` is the rule name.

If an element does not contain any validation rule classes, it will **not be** validated when calling the [.validate()](https://github.com/NYPD/ritsu.js/wiki/Methods#validate) method with two exceptions:


**First:** If the element is of type `<select>`, no validation classes are needed in the class attribute. The element will only be validated to make sure what the user selected is not `""` (empty string).

**Second:** If the input element has a rule-type of `"numeric"` and has no rule-name class specified for some reason, it will validate any `min` or `max` attributes provided and that's it.

# Default Rules

There are two different rule types: `"alpha"` and `"numeric"`. Most of the default rules are simple regex tests, however some can take in optional information. Check out various rules below for more information.

## Alpha Validation

### Zip code

**Rule Type:**<br>
`alpha`<br>
**Rule Name:**<br>
`alpha-zip`<br>
**Regex Rule:**<br>
```javascript
/(^\d{5}([\s-]?\d{4})?$)|(^[ABCEGHJKLMNPRSTVXY]{1}\d{1}[A-Z]{1} ?\d{1}[A-Z]{1}\d{1}$)/
```
**Description:**<br>
Matches all Canadian or American postal codes with different formats. For USA it is: any 5 digits followed optionally by an optional space or dash or empty string and any 4 digits after the optional space or dash. For Canada it is: certain capital letters (only one), any digit (only one), any capital letter (only one), optional space, any digit (only one), any capitol letter (only one), and and digit (only one).<br>
**Examples:**<br>
19608 | 19608-8911 | A9C1A1 | A9C 1A1

### Alpha only

**Rule Type:**<br>
`alpha`<br>
**Rule Name:**<br>
`alpha-only`<br>
**Regex Rule:**<br>
```javascript
/^([A-Za-z\s\.\-])+$/
```
**Description:**<br>
Any case insensitive Roman character with periods, dashes, and spaces.<br>
**Example:**<br>
cool | cool-beans | cool beans | mr. beans

### Alpha numeric

**Rule Type:**<br>
`alpha`<br>
**Rule Name:**<br>
`alpha-numeric`<br>
**Regex Rule:**<br>
```javascript
/^([a-zA-Z0-9]+)$/
```
**Description:**<br>
Any case insensitive Roman character and digit.<br>
**Example:**<br>
Cool | C00l | 1337 sp34k

## Numeric Validation

For all numeric elements, optionally specifying a `min` and `max` HTML attributes will add additional validation to that element. ritsu.js will first run the appropriate validation rule against the element's value and if passes then ritsu.js will then check if the elements numerical value is valid with the given `min` and/or `max` HTML attributes.

**Note:** At the moment ritsu.js does not handle different international numeric conventions for numbers e.g. `1,253,555.00` vs `1.253.555,00`. It only takes into account US-English style formats (comma separator for thousands and period separator for decimals.) This is something to be considered in a future version.

### Numeric whole

**Rule Type:**<br>
`numeric`<br>
**Rule Name:**<br>
`numeric-whole`<br>
**Regex Rule:**<br>
```javascript
/^[-]?(([\d]{1,3}(,{1}[\d]{3})*)|[\d]+)$/
```
**Description:**<br>
A negative or non negative number with optional thousands commas.<br>
**Example:**<br>
54 | -54 | -54,000 | 54000

### Numeric monetary

**Rule Type:**<br>
`numeric`<br>
**Rule Name:**<br>
`numeric-monetary`<br>
**Regex Rule:**<br>
```javascript
/^((-?[\d]{1,3}(,[\d]{3})*(\.[\d]{2})*)|-?[\d]+(\.[\d]{2})?)$/
```
**Description:**<br>
A negative or non negative monetary amount with optional thousands commas and optional hundreds decimal place.<br>
**Example:**<br>
-54 | 54 | 54.00 | -54,544 | 54,544.54

## Numeric decimal

This is one of the few default validation rules that can take additional information. If you want to specify how many decimals the element is allowed to have, add a data attribute of `data-decimal-max=""` to the particular element. e.g. `<input class="numeric numeric-decimal" type="text" data-decimal-max="4">`

**Rule Type:**<br>
`numeric`<br>
**Rule Name:**<br>
`numeric-decimal`<br>
**Regex Rule:**<br>
```javascript
/^((([\\d]{1,3}(,[\\d]{3})*)?(\\.[\\d]{1,decimalPlaces})?)|[\\d]*(\\.[\\d]{1,decimalPlaces})?)$/
```
**Description:**<br>
Taking an optional `decimalPlaces` integer (defaults to 2 if not provided), any negative or non negative number amount with optional thousands commas and optional defined / hundreds decimal place.<br>
**Example:**<br>
`undefined` -54 | `data-decimal-max="1"` 54.1 | `undefined` 54 | `undefined` 54.00 | `data-decimal-max="2"` 54.25 | `undefined` -54,544 | `data-decimal-max="8"` 54,544.54231541

### Numeric full year

**Rule Type:**<br>
`numeric`<br>
**Rule Name:**<br>
`numeric-full-year`<br>
**Regex Rule:**<br>
```javascript
/^(\d{4})$/
```
**Description:**<br>
A four digit number.<br>
**Example:**<br>
1999 | 2010 | 0000

### Numeric jQuery date
This validation rule is only for the jQuery UI [date picker](https://jqueryui.com/datepicker/) plugin. Attempting to run this rule on a non jQuery UI [date picker](https://jqueryui.com/datepicker/) will result in JavaScript exceptions.

This rule can take an additional flag. If a data attribute of `data-no-past-date` is provided on the [date picker](https://jqueryui.com/datepicker/) input, the rule will check to make sure the date the user selects is not a date in the past.

**Rule Type:**<br>
`numeric`<br>
**Rule Name:**<br>
`numeric-jquery-date`<br>
**Rule:**<br>
```javascript
var $element = $(element);

var isValid = $element.datepicker('getDate') !== null;

var isNoPastDate = element.hasAttribute('data-no-past-date');

if (isNoPastDate && isValid) {
  var date = new Date();
  var dateWithNoTime = new Date(date.getFullYear(), date.getMonth(), date.getDate());
  isValid = $element.datepicker('getDate').getTime() >= dateWithNoTime.getTime();
}

return isValid;
```
**Description:**<br>
Checks to make sure the user has selected a date from the date picker. If the `data-no-past-date` attribute is provided, it then checks to make sure the date the user selected is the current present day or a date in the future (Time is not accounted for. Just year, month, and day).<br>
**Example:**<br>
10/02/1990 | 12/12/2014 | 07/22/2020
