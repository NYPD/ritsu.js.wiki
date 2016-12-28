### [v0.2.3](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.3) (2016-12-28)
#### Highlights

- Fixed jQuery dependency issue that was checking for both `$` and `jQuery` rather than either or
- Fixed issue where numeric inputs with both min and max attributes were not being validated for both conditions properly
- First iteration of a test suite added. Run ritsu tests by calling `npm test` or `npm nyan`

See [Milestone v0.2.3](https://github.com/NYPD/ritsu.js/milestone/9?closed=1) for issues closed.

### [v0.2.2](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.2) (2016-12-7)
#### Highlights

- Fixed issue where ritsu was removing non-error .help-block spans when used in Bootstrap applications

See [Milestone v0.2.2](https://github.com/NYPD/ritsu.js/milestone/7?closed=1) for issues closed

### [v0.2.1](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.1) (2016-11-27)
#### Highlights

- Minor fixes to `<input type="file" />` handling

#### Migration Considerations
- If you were relying on `date-modified` before for file inputs dirty checking, this is now gone.

See [Milestone v0.2.1](https://github.com/NYPD/ritsu.js/milestone/6?closed=1) for issues closed.

### [v0.2.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0) (2016-10-12)
#### Highlights
- Ability to add or overwrite validation rules
- Validation rules now have error messages tied to them
- Ability to add validation and custom error messages in the HTML element
- Lots of bug fixes thanks to eslint (Still need a testing framework)

#### Migration Considerations
- The previous `numeric-date-picker` rule class has been renamed to `numeric-jquery-date`. 
- The new numeric-jquery-date rule does not handle `min`/`max` and `data-no-past-date` anymore. This is to be implemented in the date picker.
- Removed `numeric-monetary` validation rule as it was pretty much the same thing as `numeric-decimal`. Use that instead.

See [Milestone v0.2.0](https://github.com/NYPD/ritsu.js/milestone/4?closed=1) for issues closed.

### [v0.2.0-beta](https://github.com/NYPD/ritsu.js/releases/tag/v0.2.0-beta) (2016-10-06)
#### Highlights

- First beta of v0.2.0
- Ability to add new or overwrite validation rules

#### Migration Considerations
- The previous `numeric-date-picker` rule class has been renamed to `numeric-jquery-date`. This update also fixed a bug in the previous validation where the field was not being validated properly

### [v0.1.1](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.1) (2016-9-29)
#### Highlights
- Added basic email validation
- Removed Zepto.js library dependency
- Minor cosmetic improvements for the included css 

See [Milestone v0.1.1](https://github.com/NYPD/ritsu.js/milestone/5?closed=1) for issues closed.


### [v0.1.0](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0) (2016-9-28)
#### Highlights
* First non-beta release of ritsu.js
* All methods now can take either input element selectors or a container selector

### [v0.1.0-beta.2](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0-beta.2) (2016-9-21)
#### Highlights
* Code restructured to a modular design
* All methods now take optional parameters
* Fixed min/max issue with numerical validation

### [v0.1.0-beta.1](https://github.com/NYPD/ritsu.js/releases/tag/v0.1.0-beta.1) (2016-9-13)
#### Highlights
* Initial beta release