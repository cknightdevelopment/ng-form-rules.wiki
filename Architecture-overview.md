### Overview

`ng-form-rules` makes working with Angular reactive forms easier by providing a simple, powerful, and customizable rule engine library. We make common tasks simpler, such as creating a structured form, attaching validation logic, attaching editability logic, etc. 

### Ideas

* Model setting
  * Property
    * test
      * rule set

The top level construct when creating a form with `ng-form-rules` is a [model setting][link-model-settings]. Think of it as a form model on steroids. Model settings will have an array of [properties][link-properties] that represent the various controls in your form. Depending on how the properties are configured they will become either a `FormControl`, `FormGroup`, or `FormArray` depending on how the property is made. Each property will have two arrays of [tests][link-tests], one for validations and one for editability. Each test has a [rule set][link-rule-set] that defines the logic for the test.

<!-- LINKS -->
[link-model-settings]:https://github.com/cknightdevelopment/ng-form-rules/wiki/model-settings
[link-properties]:https://github.com/cknightdevelopment/ng-form-rules/wiki/properties
[link-tests]:https://github.com/cknightdevelopment/ng-form-rules/wiki/tests
[link-rule-set]:https://github.com/cknightdevelopment/ng-form-rules/wiki/rule-sets

