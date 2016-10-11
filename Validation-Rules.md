# General Info

There are various default validation rules set up in ritsu.js. All validation is done by testing the element's value against a particular validation rule.

At the moment there are 3 global rule attributes/classes that all validation rules takes into consideration:

- When a `optional` HTML class is defined on a element, no validation will occur **if and only if** it has no value or an `""` (empty string).
- When a `pattern` HTML attribute is applied to the input element, validation of that input will run **only** against that pattern regex. See [this MDN doc](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#attr-pattern) for more information.
- When a `data-error-message` HTML attribute is added to the input, the error message specified in that attibute will overwrite whatever was specified in the particular rule (if any) that validated it.

Exampled of the global attribute/classes:
```html
<!-- Valid input since there is no value and has an optional class -->
<input class="numeric numeric-whole optional" type="text" value="" />

<!-- When validated, for this element to pass validation the value has to match "abc".
The normal numeric-whole rule does not get run -->
<input class="numeric numeric-whole optional" type="text" pattern="abc" />

<!-- If this numeric-whole input failed validation, the error message "Ya dun goofed"
 gets displayed rather than the default for that rule -->
<input class="numeric numeric-whole optional" type="text" data-error-message="Ya dun goofed" />
```

To specify a validation rule to be run against a particular element, two HTML classes must be added: `rule-type` and `rule-name`.

e.g:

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

### Zip Code

**Rule Type:**  
`alpha`  
**Rule Name:**  
`alpha-zip`  
**Validation Rule:**

```javascript
/(^\d{5}([\s-]?\d{4})?$)|(^[ABCEGHJKLMNPRSTVXY]{1}\d{1}[A-Z]{1} ?\d{1}[A-Z]{1}\d{1}$)/.test(value);
```
**Description:**  
Matches all Canadian or American postal codes with different formats. For USA it is: any 5 digits followed optionally by an optional space or dash or empty string and any 4 digits after the optional space or dash. For Canada it is: certain capital letters (only one), any digit (only one), any capital letter (only one), optional space, any digit (only one), any capitol letter (only one), and and digit (only one).  
**Valid Values:**

- 19608
- 19608-8911
- A9C1A1
- A9C 1A1

### Alpha Only

**Rule Type:**  
`alpha`  
**Rule Name:**  
`alpha-only`  
**Validation Rule:**

```javascript
/^([A-Za-z\s\.\-])+$/.test(value);
```
**Description:**  
Any case insensitive Roman character with periods, dashes, and spaces.  
**Valid Values:**

- cool
- cool-beans
- cool beans
- mr. beans

### Alphanumeric

**Rule Type:**  
`alpha`  
**Rule Name:**  
`alpha-numeric`  
**Validation Rule:**

```javascript
/^([a-zA-Z0-9]+)$/.test(value);
```
**Description:**  
Any case insensitive Roman character and digit.  
**Valid Values:**
- Cool
- C00l
- 1337 sp34k

## Numeric Validation

For all numeric elements, optionally specifying a `min` and `max` HTML attributes will add additional validation to that element. ritsu.js will first run the appropriate validation rule against the element's value and if passes then ritsu.js will then check if the elements numerical value is valid with the given `min` and/or `max` HTML attributes.

**Note:** At the moment ritsu.js does not handle different international numeric conventions for numbers e.g. `1,253,555.00` vs `1.253.555,00`. It only takes into account US-English style formats (comma separator for thousands and period separator for decimals.) This is something to be considered in a future version.

**Note 2:** If the field value is not a standard number, e.g. `12:54` (time) or `12/12/2016` (date), then the `min` and `max` HTML attribute validation will be skipped. So if it can't be converted into a `number` then it won't be validated for `min` and `max` unless otherwise specified in the default validation rules documentation. You will need to implement your own [`ValidationRule`](https://github.com/NYPD/ritsu.js/wiki/Types#validationrule) to account for this.

### Whole Number

**Rule Type:**  
`numeric`  
**Rule Name:**  
`numeric-whole`  
**Optional Input Attributes:**

- `data-no-thousands-separator`
  - If present, this Boolean attribute indicates the input value should not have any comma separators for the thousands places.

**Validation Rule:**  
```javascript
/^[-]?(([\d]{1,3}(,{1}[\d]{3})*)|[\d]+)$/.test(value);
```
**Description:**  
A negative or non negative number with optional thousands commas.  
**Valid Values:**  
- 54
- -54
- -54,000
-  54000

### Decimal Amount

**Rule Type:**  
`numeric`  
**Rule Name:**  
`numeric-decimal`  
**Optional Input Attributes:**  
- `data-decimal-max`
  - This attribute specifies the maximum (numeric) amount of decimal places the input value is allowed to have.
- `data-no-thousands-separator`
  - If present, this Boolean attribute indicates the input value should not have any comma separators for the thousands places.

**Validation Rule:**  
```javascript
/^((([\\d]{1,3}(,[\\d]{3})*)?(\\.[\\d]{1,decimalPlaces})?)|[\\d]*(\\.[\\d]{1,decimalPlaces})?)$/.test(value);
```
**Description:**  
Taking an optional `decimalPlaces` integer (defaults to 2 if not provided), any negative or non negative number amount with optional thousands commas and optional defined / hundreds decimal place.  
**Valid Values:**  
- -54
- 54.1
  - `data-decimal-max="1"`
- 54.1
- 54.00
- 54.25
  - `data-decimal-max="2"`
- -54,544
- 54,544.54231541
  - `data-decimal-max="8"`

### Full Year

**Rule Type:**  
`numeric`  
**Rule Name:**  
`numeric-full-year`  
**Validation Rule:**  
```javascript
/^(\d{4})$/.test(value);
```
**Description:**  
Validates to make sure it is a four digit number.  
**Valid Values:**
- 1999
- 2010
- 0000

### jQuery Datepicker
This validation rule is only for the jQuery UI [date picker](https://jqueryui.com/datepicker/) plugin. Attempting to run this rule on a non jQuery UI [Datepicker](https://jqueryui.com/datepicker/) will result in JavaScript exceptions.

**Note:** Although not number, this default [ValidationRule](https://github.com/NYPD/ritsu.js/wiki/Types#validationrule) has custom logic to handle the `min` and `max` HTML attributes.

**Rule Type:**  
`numeric`  
**Rule Name:**  
`numeric-jquery-datepicker`  
**Optional Input Attributes:**  
- `data-no-past-date`
  -  If present, this Boolean attribute indicates that the user can not select a date in the past. Only the current date or forward.
- `min`
  - This attribute specifies the minimum (UNIX time in milliseconds) date the user can select from the Datepicker. Keep in mind Datepicker widget does not does not account for time (hours, minutes, seconds).
- `max`
  - This attribute specifies the maximum (UNIX time in milliseconds) date the user can select from the Datepicker. Keep in mind Datepicker widget does not does not account for time (hours, minutes, seconds).

**Validation Rule:**  
```javascript
var $element = $(element);
var isValid = $element.datepicker('getDate') !== null;

if (!isValid) return isValid; //Its not valid, no point to validate it more

var dateSelectedInMillis = $element.datepicker('getDate').getTime();
var isNoPastDate = element.hasAttribute('data-no-past-date');

if (isNoPastDate) {
  var date = new Date();
  var dateWithNoTime = new Date(date.getFullYear(), date.getMonth(), date.getDate());
  isValid = dateSelectedInMillis >= dateWithNoTime.getTime();
}

if (!isValid) return isValid; //Its not valid, no point to validate it more

var minAttr = element.getAttribute('min');
var maxAttr = element.getAttribute('max');

var minLimit = (minAttr === '' || minAttr === null) ? null : Number(minAttr);
var maxLimit = (maxAttr === '' || maxAttr === null) ? null : Number(maxAttr);

var hasMinLimit = minLimit !== null;
var hasMaxLimit = maxLimit !== null;

if (hasMinLimit && hasMaxLimit) {
  isValid = dateSelectedInMillis >= minLimit || dateSelectedInMillis <= maxLimit;
} else if (hasMinLimit) {
  isValid = dateSelectedInMillis >= minLimit;
} else if (hasMaxLimit) {
  isValid = dateSelectedInMillis <= maxLimit;
}

return isValid;
```
**Description:**  
Checks to make sure the user has selected a date from the date picker. If the `data-no-past-date` attribute is provided, it then checks to make sure the date the user selected is the current present day or a date in the future (Time is not accounted for. Just year, month, and day).  
**Valid Values:**
- 10/02/1990
- 12/12/2014
- 07/22/2020
