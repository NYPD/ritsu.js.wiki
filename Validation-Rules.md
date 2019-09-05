# General Info

There are various default validation rules set up in ritsu.js. All validation is done by testing the element's value against a particular validation rule.

**Adding a Rule**:

There are two ways of adding a rule to a particular form input.

1. Adding two HTML classes to the input: `rule-type` and `rule-name`. e.g:

  ```html
  <input class="numeric numeric-whole" type="text"/>
  ```

  `numeric` is the rule type and `numeric-whole` is the rule name.

2. Adding a `pattern=""` attribute to the input. e.g:

  ```html
  <input type="text" pattern="abc" required />
  ```

  Adding a pattern attribute requires no `rule-type` or `rule-name` to be added. When ristu.js runs validation on a input with a pattern attribute, the input will **only** be validated against that pattern regex. Ritsu.js will first attempt to use the pattern regex with the /u unicode flag. If the browser does not support this, ritsu will fallback to a no flag regex. See [this MDN doc](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#attr-pattern) for more information on the pattern attribute or [this MDN doc](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) for information on the RegExp object ritsu uses internally.

**Global Rule Attributes**  
At the moment there are 2 global rule attributes/classes that all validation rules takes into consideration:

- When **NO** `required` HTML attribute is defined on a input element, validation will still occur **if and only if** it has a value or does not contain an `""` (empty string).
  - This means by default all input or select elements are optional unless otherwise specified by the `required` attribute
- When a `data-error-message` HTML attribute is added to the input, the error message specified in that attibute will overwrite whatever was specified in the particular rule (if any) that validated it.

Examples of the global attribute/classes:
```html
<!-- Valid input since there is no value and is not required -->
<input class="numeric numeric-whole" type="text" value="" />

<!-- Invalid input since there is a value even if it is not required -->
<input class="numeric numeric-whole" type="text" value="coolValue" />

<!-- If this numeric-whole input failed validation, the error message "Ya dun goofed"
 gets displayed rather than the default for that rule -->
<input class="numeric numeric-whole" type="text" data-error-message="Ya dun goofed" required/>
```

**Input Support**:  

ritsu.js supports almost any input type available including any new fancy HTML 5 inputs. If an input contains a `value` attribute, ritsu should be able to validate it with any rules specified.

The only input with a `value` attribute that does not get validated is the `type="hidden"` input. Hidden input are not controlled directly by the user which in result there is no need to validate in the front-end.

The `type="file"` input does get validated, but no validation class/rule gets run on it. ritsu.js only checks to see that if the input is required it should contain either a `data-simple-file-hash` or an actual file attached to it. See [.storeInitialFormValues()](https://github.com/NYPD/ritsu.js/wiki/Methods#storeinitialformvalues) for more information regarding the `data-simple-file-hash` attribute.

**Other Deets**:

If an element does not contain any validation rule classes, it will still be validated when calling the [.validate()](https://github.com/NYPD/ritsu.js/wiki/Methods#validate) method under a few conditions:

- **First:** If an element has no rule-type or rule-class and has a `required` attribute, it will still be validated to make sure the value if not empty.

- **Second:** If the element is of type `<select>` and has a `required` attribute, no validation classes are needed in the class attribute. The element will only be validated to make sure what the user selected is not `""` (empty string).

- **Third:** If the input element has a rule-type of `"numeric"` and has no rule-name class specified for some reason, it will validate any `min` or `max` attributes provided and that's it.

- **Forth:** If the input element has a `required` and a rule-type, but has no rule-name class specified for some reason, the input will be marked invalid and a console warning will be printed.

# Default Rules

There are two different rule types: `"alpha"` and `"numeric"`. Most of the default rules are simple regex tests, however some can take in optional information. Check out various rules below for more information.

## Alpha Validation

### Alpha Only

**Rule Type:**  
`alpha`  
**Rule Name:**  
`alpha-only`  
**Optional Input Attributes:**

- `data-no-space`
  - If present, this Boolean attribute indicates the input value should not have any space characters.

**Validation Rule:**

```javascript
var noSpace = element.hasAttribute('data-no-space');

var alphaOnlyRegexString = '^([A-Za-z@\.\-])+$';
var alphaOnlyRegex = new RegExp(alphaOnlyRegexString.replace(/@/g, noSpace ? '' : '\\s'));

alphaOnlyRegex.test(value);
```

**Description:**  
Any case insensitive Roman character with periods, dashes, and spaces (If allowed).  
**Valid Values:**

- cool
- cool-beans
- cool beans
- mr. beans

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
Matches all Canadian or American postal codes with different formats. For USA: any 5 digits followed optionally by an optional space or dash or empty string and any 4 digits after the optional space or dash. For Canada: certain capital letters (only one), any digit (only one), any capital letter (only one), optional space, any digit (only one), any capitol letter (only one), and and digit (only one).  
**Valid Values:**

- 19608
- 19608-8911
- A9C1A1
- A9C 1A1

### Alphanumeric

**Rule Type:**  
`alpha`  
**Rule Name:**  
`alpha-numeric`  
**Optional Input Attributes:**

- `data-no-space`
  - If present, this Boolean attribute indicates the input value should not have any space characters.

**Validation Rule:**
```javascript
var noSpace = element.hasAttribute('data-no-space');
var alphaNumericRegexString = '^([a-zA-Z0-9@]+)$';
var alphaNumericRegex = new RegExp(alphaNumericRegexString.replace(/@/g, noSpace ? '' : '\\s'));

alphaNumericRegex.test(value);
```

**Description:**  
Any case insensitive Roman character, digit, and space (If allowed).  
**Valid Values:**

- Cool
- C00l
- 1337sp34k
- I l1ke numn3r5

### Alpha Email

**Rule Type:**  
`alpha`  
**Rule Name:**  
`alpha-email`  
**Validation Rule:**

```javascript
/^(\S+@\S+\.\S+)$/.test(element.value);
```

**Description:**  
One or more non space charater + literal `@`, + One or more non space charater + literal `.` + One or more non space charater.
It does not check tld nor special character validity.  
**Valid Values:**

- a@a.a
- bob@google.com
- cool-beans@beans.com.uk
- $#%@$%@$.com

## Numeric Validation

For all numeric elements, optionally specifying a `min` and `max` HTML attributes will add additional validation to that element. ritsu.js will first run the appropriate validation rule against the element's value and if it passes, then ritsu.js will then check if the elements numerical value is valid with the given `min` and/or `max` HTML attributes.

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
- 54000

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

### _Full Year_

>Depreacated since v1.3.0. Use numeric whole instead with min/max attributes.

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

**Rule Type:**  
`numeric`  
**Rule Name:**  
`numeric-jquery-date`  

**Validation Rule:**  

```javascript
var $element = $(element);
var isValid = $element.datepicker('getDate') !== null;

return isValid;
```

**Description:**  
Checks to make sure the user has selected a date from the date picker. If there is any date constraints, those should be implemented in the date picker, to appropriately show the user what they can select.  

**Valid Values:**

- 10/02/1990
- 12/12/2014
- 07/22/2020
