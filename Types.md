## ValidationRule

A ValidationRule object is a specific ritsu.js object that is used to validate a particular input element's value. It contains three fields:

  - ruleType
    - optional
    - type: `String` either `"alpha"` or `"numeric"`
    - Only needed when adding new rules to determine validation behavior. At the moment the only difference is that `"numeric"` rules will automatically validate against the `min` and `max` attribute provided on a input element.
  - ruleClass
    - required
    - type: `String`
    - The name identifier the rule. This identifier is what input elements should use in their `class=""` attribute to specify to run this particular rule.
  - validationFunction
    - required
    - type: `function` with a return type of `Boolean`
    - a function taking in the `element` to be validated as a parameter. It then returns a boolean stating if the element is valid (`true`) or invalid (`false`).
  - errorMessage
    - optional
    - type: `function` with a return type of `String` **or** `String`
    - a function taking in the `element` that failed validation as a parameter. It then returns a custom string error message to display. If `errorMessage` is not provided, ritsu.js will default this to a function that returns "Invalid value".

Quick Examples:
``` javascript
//This rule will get a default error message of "Invalid value"
{ruleType: "numeric", ruleClass: "numeric-odd", validationFunction: coolFunction}
{ruleType: "numeric", ruleClass: "numeric-odd", validationFunction: coolFunction, errorMessage: coolErrorMessageFunction}
{ruleType: "numeric", ruleClass: "numeric-odd", validationFunction: coolFunction, errorMessage: "Number needs to be odd"}
```
Internally, the `errorMessage` attribute is **always** going to be a function with a return type of `string`. However for convenience, if ritsu.js detects this is a `string`, it will create a basic no logic function for you that returns that exact string. Also for convenience, if no `errorMessage` attribute is defined, ritsu.js will simply assign it a default function that return "Invalid value".

**Note:** If you are trying to add a new rule but the `ruleClass` identifier already  exists in ritsu.js, ritsu.js will simply overwrite that rule with whatever you you passed in.
