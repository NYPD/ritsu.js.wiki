# rules API

The rules API gives you access and control to the rules storage that is used in validation. Simply access this API by calling `ritsu.rules` in your JavaScript code.

**Note:** Keep in mind rules will not run if the element is blank and NOT required. It will follow the same logic as the default ritsu rules.

## .addValidationRule()

> void method.

### _.addValidationRule(ruleType, ruleClass, validationFunction, [errorMessage])_ <sub><sup>Since: [v0.2.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)</sup></sub>

**Parameter** : ruleType  
**Type** : `String` with a value of `"alpha"` or `"numeric"`  
**Description** : Rule type identifier to determine validation behavior.

**Parameter** : ruleClass  
**Type** : `String`  
**Description** : A string identifier for the rule to be added or updated

**Parameter** : validationFunction  
**Type** : `function` with a return type of `Boolean`  
**Description** : a function taking in the `element` to be validated as a parameter. It then returns a boolean stating if the element is valid (`true`) or invalid (`false`).

**Parameter** : errorMessage  
**Type** : `String`  
**Description** : A string error message to display if an element fails this rule

### _.addValidationRule(ruleType, ruleClass, validationFunction, [errorMessageFunction])_ <sub><sup>Since: [v0.2.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)</sup></sub>

**Parameter** : ruleType  
**Type** : `String` with a value of `"alpha"` or `"numeric"`  
**Description** : Rule type identifier to determine validation behavior.

**Parameter** : ruleClass  
**Type** : `String`  
**Description** : A string identifier for the rule to be added or updated

**Parameter** : validationFunction  
**Type** : `function` with a return type of `Boolean`  
**Description** : a function taking in the `element` to be validated as a parameter. It then returns a boolean stating if the element is valid (`true`) or invalid (`false`).

**Parameter** : errorMessageFunction  
**Type** : `function`  
**Description** : A `function` that takes in the HTML element that failed this rule as a parameter and return a `string` error message.  

### _.addValidationRule(rule)_ <sub><sup>Since: [v0.2.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)</sup></sub>

**Parameter** : rule  
**Type** : [`ValidationRule`](https://github.com/NYPD/ritsu.js/wiki/Types#validationrule)  
**Description** : A single [ValidationRule](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules) object

### _.addValidationRule(rules)_ <sub><sup>Since: [v0.2.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)</sup></sub>

**Parameter** : rules  
**Type** : `Array`  
**Description** : An array of [ValidationRule](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules) objects

Ideally the default rules in ritsu.js should be able to cover most validation scenarios. However, if the need for a custom validation arises, the `.addValidationRule()` method will allow you to add an additional rule(s) to be used during the main `ritsu.validate()` operation. If there is a few one-off inputs that need a particular validation rule or a particular rule error message, consider using the global validation rule input attributes `pattern`and `data-error-message`. More info on those attributes can be found [here.](https://github.com/NYPD/ritsu.js/wiki/Validation-Rules#general-info)

Note: When trying to add a new rule but the `ruleClass` identifier already  exists in ritsu.js, ritsu.js will simply overwrite that rule with whatever you you passed in.

Note 2: When adding a validation rule, regardless of which method type you use, keep in mind that `errorMessage` / `errorMessageFunction` is optional, even  when passing a single [ValidationRule](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules) object or an array of them (click on the link for more info).

**Example**:

Adding A Single ValidationRule:

```javascript

var sillyValidationFunction = function(element) {return true};

/*
 * Adding a new rule that will validate all input elements with a "numeric-silly"
 * class and simply mark them as valid since we are passing in a silly function.
 *
 * This rule would return a default error message of "Invalid value" since we did not
 * provide an errorMessage or errorMessageFunction
 */
ritsu.rules.addValidationRule("numeric", "numeric-silly", sillyValidationFunction);

/*
 * Update the existing standard "numeric-whole" ValidationRule that comes by default in
 * ritsu.js to make it use our silly validation function we wrote instead
 *
 * This rule would return the error message of "Cool beans"
 */
ritsu.rules.addValidationRule("numeric", "numeric-whole", sillyValidationFunction, "Cool beans");

/*
 * Create a new rule object literal to validate all inputs with a class of "numeric-silly".
 * If it fails validation, the error message of "Too silly" will be displayed when applicable.
 */
var newRule = {ruleType : "numeric", ruleClass: "numeric-silly", validationFunction: sillyValidationFunction, errorMessage: "Too silly"};
ritsu.rules.addValidationRule(newRule);

```

Adding Multiple ValidationRules:

```javascript
var sillyValidationFunction = function(element) {return true};

ritsu.rules.addValidationRule([
  {ruleType : "numeric", ruleClass: "numeric-silly", validationFunction: sillyValidationFunction}, //add rule
  {ruleType : "numeric", ruleClass: "numeric-silly2", validationFunction: sillyValidationFunction}, //add rule
   //update rule since "numeric-whole" already exists
  {ruleType : "numeric", ruleClass: "numeric-whole", validationFunction: sillyValidationFunction}
]);
```

## .getRuleByRuleClass()

> returns a [`ValidationRule`](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules)

### _.getRuleByRuleClass(ruleClass)_ <sub><sup>Since: [v0.2.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)</sup></sub>

**Parameter** : ruleClass  
**Type** : `String`  
**Description** : Returns the [`ValidationRule`](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules) found in the current set of validation rules using the `ruleClass` property. If no valdiation rule is found it returns `null`.

### _.getRuleByRuleClass(ruleClasses)_ <sub><sup>Since: [v0.2.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0)</sup></sub>

**Parameter** : ruleClass  
**Type** : `Array` of `strings`  
**Description** : Returns the **first** [`ValidationRule`](https://github.com/NYPD/ritsu.js/wiki/Types#validationrules) found in the current set of validation rules using the `ruleClass` property. If no valdiation rule is found it returns `null`.

When calling this method with an `array` of html classes, **the first rule match** it finds will be returned, not all the rules that match. This is provided as a helper method when you want to pass all of the input's HTML classes rather than parse it out. Otherwise this method simply finds and returns the validation rule that is currently active in ritsu.js.

**Example**:

```javascript
var numericWholeRule = ritsu.rules.getRuleByRuleClass('numeric-whole');

var elementClassString = element.getAttribute('class');
var elementClasses = elementClassString.split(' '); //Not null safe

var elementRule = ritsu.rules.getRuleByRuleClass(elementClasses);
```