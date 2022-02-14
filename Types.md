## ValidationRule

A ValidationRule object is a specific ritsu.js object that is used to validate a particular input element's value. It contains these properties:

- ruleType
  - required
  - type: `String` either `"alpha"` or `"numeric"`
  - Only needed when adding new rules to determine validation behavior. At the moment the only difference is that `"numeric"` rules will automatically validate against the `min` and `max` attribute provided on a input element.
- ruleClass
  - required
  - type: `String`
  - The name identifier of the rule. This identifier is what input elements should use in their `class=""` attribute to specify to run this particular rule.
- validationFunction
  - required
  - type: Function (HTML Element element)
  - a function taking in the `element` to be validated as a parameter. It then returns a `Boolean` stating if the element is valid (`true`) or invalid (`false`).
- errorMessage
  - optional
  - Type A: Function (HTML Element element)
  - Type B: `String`
  - When a function is used, the function is passed in the `element` that failed validation as a parameter. It then should return a custom string error message to display for that particular element. If a String is passed in directly instead, that string is used as the error message itself for every element that failed. If `errorMessage` is not provided, ritsu.js will default this to a function that returns "Invalid value".

##### Examples:
``` javascript

let coolFunction = function(element) {
  console.log('Super cool function bro');
};

let coolErrorMessageFunction = function(element) {
  console.log('This element failed validation:' + element);
};

{ //This rule will get a default error message of "Invalid value"
  ruleType: "numeric",
  ruleClass: "numeric-odd",
  validationFunction: function(element) {
    var isFinite = Number.isFinite(element.value);
    return isFinite? Number.parseInt(element.value) % 2 !== 1 : false;
  }
}

{ruleType: "numeric", ruleClass: "numeric-odd", validationFunction: coolFunction, errorMessage: coolErrorMessageFunction}
{ruleType: "numeric", ruleClass: "numeric-odd", validationFunction: coolFunction, errorMessage: "Number needs to be odd"}
```

Internally, the `errorMessage` attribute is **always** going to be a function with a return type of `string`. However for convenience, if ritsu.js detects this is a `string`, it will create a basic no logic function for you that returns that exact string. Also for convenience, if no `errorMessage` attribute is defined, ritsu.js will simply assign it a default function that return "Invalid value".

> **Note:** If you are trying to add a new rule but the `ruleClass` identifier already  exists in ritsu.js, ritsu.js will simply overwrite that rule with whatever you passed in.

## RitsuSelector

A RitsuSelector is a glorified parameter that is used in various methods throughout the application. It essentially allows the user to pass in a multitude of different parameter types in order to select and or operate on form elements found inside the dom.

Over the various versions of ritsu.js, this RitsuSelector allowed for more and more parameter types. Below is a table depicting which parameter types you can pass into a method that takes in a RitsuSelector and which version it got added in.

| Type               | Description                                            | Version Added |
| ------------------ | ------------------------------------------------------ | ------------: |
| jQuery Object      | A jQuery object containing form elements or containers | v0.1.0        |
| HTML Element       | An object from the DOM                                 | v1.1.0        |
| HTML Element Array | An array of HTML elements                              | v1.1.0        |
| CSS Selector       | A set of CSS rules to define the element to find       | v1.2.0        |
| NodeList           | A collection of Nodes                                  | v1.3.0        |
| HTMLCollection     | A generic collection of Elements                       | v1.3.0        |


##### Examples:
``` JavaScript
// jQuery Object
let $input = $('#cool-input');
ritsu.validate($input);

//HTML Element
let inputElement = document.getElementByID('cool-input');
ritsu.validate(inputElement);

//HTML Element Array
let inputElement = document.getElementByID('cool-input');
let inputElement2 = document.getElementByID('lame-input');
ritsu.validate([inputElement, inputElement2]);

// CSS Selector
ritsu.validate('#cool-input');

// NodeList
let inputNodeList = document.querySelectorAll('input');
ritsu.validate(inputNodeList);

// HTMLCollection
let inputHtmlCollecttion = document.getElementsByTagName('input');
ritsu.validate(inputHtmlCollecttion);
```

> **Note:** Prior to v1.3.0 ritsu.js only accepted one container element in the jQuery Object, HTML Element Array, and CSS Selector. If multiple containers are passed, ritsu.js will take the first container it has and find all the form elements inside that container and ignore the other form elements in the other containers.

> To make things more complicated, if you pass in a container first followed by a HTML Element, ritsu.js will still just use that first container and ignore the HTML Element. If you pass in a HTML Element first _**followed**_ by a container, ritsu will think the container is an actual form Element and attempt to validate it... These issues have been fixed/enhanced in the v1.3.0 update.

> Examples of these quirks are shown below:

 ``` JavaScript
//If jQuery selects multiple divs, ritsu will take the first one in that array
ritsu.validate($('div'));

//ritsu will use the div and leave the span out hanging
let div = document.querySelector('div');
let span = document.querySelector('span');
ritsu.validate([div, span]);

//Whatever container document.querySelectorAll('div, span') puts in to the NodeList first is the one used
ritsu.validate('div, span');
```

## ErrorMessageObject

An object returned by the [getErrorMessagesAsObjects()](https://github.com/NYPD/ritsu.js/wiki/Methods#storeinitialformvalues) method. It contains these properties:

- input
  - type: `HTML Element`
  - The invalid HTML Element input
- errorMessage
  - type: `String`
  - The error message associated with the invalid HTML Element input

**Example**:

```json
{
  'input': htmlInputElement,
  'errorMessage': 'error message string'
}
```
