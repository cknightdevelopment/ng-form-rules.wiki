### Overview

Rule sets dictate if a [test][link-tests] passes or fails. Tests have two collections of rule sets, one for checks and one for conditions. A rule set can be either a _rule_ implemented as `Rule<T>` or a _rule group_ implemented as `RuleGroup<T>`.

#### Rule

:zap: [View example][sb-rule] :zap: 

Rules are created by calling `rule()` or `ruleAsync()` from `ModelSettingsBuilder`, which each take a function as a parameter. This function will serve as the logic for the rule. It will receive contextual data from the form as parameters and return a `boolean` (or `Observable<boolean>` for `ruleAsync()`) determining if the rule passed. The function receives two pieces of contextual data:

* Data from one level _up_ in the form. This will be the data of the `FormGroup` or `FormArray` that the property's form control belongs to.
* Data from the root of the form (the data for the entire form)

 With this contextual data you could potentially use any data property in the form as part of your rule's logic. 
 
 `rule()` and `ruleAsync()` can also take an optional second parameter to further configure the rule, namely defining the rule's dependency properties. We have an [entire page on dependency properties][link-dependency-properties], for now just know they are the properties that your rule can listen for value changes to and react by re-evaluating your rule.
 
 Here is pseudo-code example:
 
 ```typescript
 builder.rule((address, person) => {
    return address.city == "Los Angeles" && person.age == 30;
  }, { 
  dependencyProperties: ['../age'] 
 }
 ```

#### Rule Group

:zap: [View example][sb-rule-group] :zap: 

Rule groups are created by calling `ruleGroup()` from `ModelSettingsBuilder`, which takes an array of rule sets as a parameter. Since a rule set will be either a _rule_ or a _rule group_ this means that rule groups can be nested infinitely, allowing for ultimate control and flexibility. `ruleGroup()` can also take an optional second parameter to further configure the rule group, namely whether all its rule sets must pass in order for the group itself to pass (versus just requiring one to pass).

 Here is pseudo-code example:
 
 ```typescript
builder.ruleGroup([
  // builder.rule()...
  // builder.ruleGroup()...
], {
  resultRequirements: ResultsPassRequirement.AllPass
});
 ```

### Example

Let's take the following scenario and create some rule sets:

> You own an apartment and are looking to rent it out. You are willing to show the apartment to a potential renter if they meet these requirements:
> * Not a convicted felon 
> * **AND**
>     * Has a good credit score, has no pets, and does not smoke
>     * **OR**
>     * Has full year rent payment upfront

Here is how this logic would be expressed in a [model setting][link-model-settings] using rules and rule groups:


<!-- LINKS -->
[link-tests]:https://github.com/cknightdevelopment/ng-form-rules/wiki/tests
[link-model-settings]:https://github.com/cknightdevelopment/ng-form-rules/wiki/model-settings
[link-dependency-properties]:https://github.com/cknightdevelopment/ng-form-rules/wiki/dependency-properties
[sb-rule]:https://stackblitz.com/edit/ngfr-rule?file=src%2Fapp%2Fapp.component.ts
[sb-rule-group]:https://stackblitz.com/edit/ngfr-rule-group?file=src%2Fapp%2Fapp.component.ts