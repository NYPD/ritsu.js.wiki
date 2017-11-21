## ValidationRule

A ValidationRule object is a specific ritsu.js object that is used to validate a particular input element's value. It contains these fields:

  - ruleType
    - required
    - type: `String` either `"alpha"` or `"numeric"`
    - Only needed when adding new rules to determine validation behavior. At the moment the only difference is that `"numeric"` rules will automatically validate against the `min` and `max` attribute provided on a input element.
  - ruleClass
    - required
    - type: `String`
    - The name identifier the rule. This identifier is what input elements should use in their `class=""` attribute to specify to run this particular rule.
  - validationFunction
    - required
    - type: Function (HTML Element element)
    - a function taking in the `element` to be validated as a parameter. It then returns a `Boolean` stating if the element is valid (`true`) or invalid (`false`).
  - errorMessage
    - optional
    - Type A: Function (HTML Element element)
    - Type B: `String`
    - When a function is used, the function is passed in the `element` that failed validation as a parameter. It then should return a custom string error message to display for that particular element. If a String is passed in directly instead, that string is used as the error message itself for every element that failed. If `errorMessage` is not provided, ritsu.js will default this to a function that returns "Invalid value".

Quick Examples:
``` javascript
//This rule will get a default error message of "Invalid value"
{ruleType: "numeric", ruleClass: "numeric-odd", validationFunction: coolFunction}
{ruleType: "numeric", ruleClass: "numeric-odd", validationFunction: coolFunction, errorMessage: coolErrorMessageFunction}
{ruleType: "numeric", ruleClass: "numeric-odd", validationFunction: coolFunction, errorMessage: "Number needs to be odd"}
```
Internally, the `errorMessage` attribute is **always** going to be a function with a return type of `string`. However for convenience, if ritsu.js detects this is a `string`, it will create a basic no logic function for you that returns that exact string. Also for convenience, if no `errorMessage` attribute is defined, ritsu.js will simply assign it a default function that return "Invalid value".

**Note:** If you are trying to add a new rule but the `ruleClass` identifier already  exists in ritsu.js, ritsu.js will simply overwrite that rule with whatever you passed in.
