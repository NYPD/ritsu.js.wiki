# General Info

There are various default validation set up in ritsu.js. All validation is done by testing the element's value against a particular validation rule. When a `optional` HTML class is defined on a element, no validation will occur **if and only if** it has no value or an `""` (empty string).

If an element does not contain any validation rule classes, it will **not be** validated when calling the [.validate()](https://github.com/NYPD/ritsu.js/wiki/Methods#validate) method with the exception of `<select>`'s. A `<select>` element will only be validated to make sure what the user selected is not `""` (empty string).

To specify a validation rule to be run against a particular element, two HTML classes must be added: `rule-type` and `rule-name`.

For example:

```html
<input class="numeric numeric-whole" type="text"/>
```

`numeric` is the rule type and `numeric-whole` is the rule name.

There are two different rule types: `alpha` and `numeric`. To specify which validation rules to apply see the various rules below.

# Alpha Validation

## Zip code

**Group Class:**<br>
`alpha`<br>
**Group Rule Class:**<br>
`alpha-zip`<br>
**Regex Rule:**<br>

```javascript
/(^\d{5}([\s-]?\d{4})?$)|(^[ABCEGHJKLMNPRSTVXY]{1}\d{1}[A-Z]{1} ?\d{1}[A-Z]{1}\d{1}$)/
```

**Description:**<br>
Matches all Canadian or American postal codes with different formats. For USA it is: any 5 digits followed optionally by an optional space or dash or empty string and any 4 digits after the optional space or dash. For Canada it is: certain capital letters (only one), any digit (only one), any capital letter (only one), optional space, any digit (only one), any capitol letter (only one), and and digit (only one).<br>
**Examples:**<br>
19608 | 19608-8911 | A9C1A1 | A9C 1A1

## Alpha only

**Group Class:**<br>
`alpha`<br>
**Group Rule Class:**<br>
`alpha-only`<br>
**Regex Rule:**<br>

```javascript
/^([A-Za-z\s\.\-])+$/
```

**Description:**<br>
Any case insensitive Roman character with periods, dashes, and spaces.<br>
**Example:**<br>
cool | cool-beans | cool beans | mr. beans

## Alpha numeric

**Group Class:**<br>
`alpha`<br>
**Group Rule Class:**<br>
`alpha-numeric`<br>
**Regex Rule:**<br>

```javascript
/^([a-zA-Z0-9]+)$/
```

**Description:**<br>
Any case insensitive Roman character and digit.<br>
**Example:**<br>
Cool | C00l | 1337 sp34k

# Numeric Validation

For all numeric elements, optionally specifying a `min` and `max` HTML attributes will add additional validation to that element. ritsu.js will first run the appropriate validation rule against the element's value and if passes the ritsu.js it will then check if the elements numerical value is valid with the given `min` and/or `max` HTML attributes.

**Note:** At the moment ritsu.js does not handle different international numeric conventions for numbers e.g. `1,253,555.00` vs `1.253.555,00`. It only takes into account US-English style formats (comma separator for thousands and period separator for decimals.) This is something to be considered in a future version.

## Numeric whole

**Group Class:**<br>
`numeric`<br>
**Group Rule Class:**<br>
`numeric-whole`<br>
**Regex Rule:**<br>

```javascript
/^[-]?(([\d]{1,3}(,{1}[\d]{3})*)|[\d]+)$/
```

**Description:**<br>
A negative or non negative number with optional thousands commas.<br>
**Example:**<br>
54 | -54 | -54,000 | 54000

## Numeric monetary

**Group Class:**<br>
`numeric`<br>
**Group Rule Class:**<br>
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

This is one of the few default regexes that can take a additional parameter. If you want to specify how many decimals the element is allowed to have, add a data attribute of `data-decimal-max=""` to the particular element. e.g. `<input class="numeric numeric-decimal" type="text" data-decimal-max="4">`

**Group Class:**<br>
`numeric`<br>
**Group Rule Class:**<br>
`numeric-decimal`<br>
**Regex Rule:**<br>

```javascript
/^((([\\d]{1,3}(,[\\d]{3})*)?(\\.[\\d]{1,decimalPlaces})?)|[\\d]*(\\.[\\d]{1,decimalPlaces})?)$/
```

**Description:**<br>
Taking an optional `decimalPlaces` integer (defaults to 2 if not provided), any negative or non negative number amount with optional thousands commas and optional defined / hundreds decimal place.<br>
**Example:**<br>
`(undefined) data-decimal-max` -54 | `data-decimal-max="1"` 54.1 | `(undefined) data-decimal-max` 54 | `(undefined) data-decimal-max` 54.00 | `data-decimal-max="2"` 54.25 | `(undefined) data-decimal-max` -54,544 | `data-decimal-max="8"` 54,544.54231541

## Numeric full year

**Group Class:**<br>
`numeric`<br>
**Group Rule Class:**<br>
`numeric-full-year`<br>
**Regex Rule:**<br>

```javascript
/^(\d{4})$/
```

**Description:**<br>
A four digit number.<br>
**Example:**<br>
1999 | 2010 | 0000

## Numeric date picker

**Group Class:**<br>
`numeric`<br>
**Group Rule Class:**<br>
`numeric-date-picker`<br>
**Regex Rule:**<br>

```javascript
/^(\d{2}\/\d{2}\/\d{4})$/
```

**Description:**<br>
A date String in the format of MM/dd/YYYY. It _DOES NOT_ check for validity of the month or day number.<br>
**Example:**<br>
10/02/1990 | 12/12/2014 | 84/65/1990
