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

e.g. `{ruleType: "numeric", ruleClass: "numeric-odd", validationFunction: coolFunction}`

**Note:** If you are trying to add a new rule but the `ruleClass` identifier already  exists in ritsu.js, ritsu.js will simply update that rules `validationFunction` with whatever you decalred.
