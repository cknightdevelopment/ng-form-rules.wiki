### Overview

Rule sets dictate whether a [test][link-tests] passes or fails. Tests have two collections of rule sets, checks and conditions. A rule set will be either a rule implemented as `Rule<T>` or a rule group implemented as `RuleGroup<T>`.

#### Rule

Rules are created by using `rule()` or `ruleAsync()` from `ModelSettingsBuilder`. These both take a function that serves as the actual logic of the rule. This function will receive contextual data from the form and return a `boolean` (or `Observable<boolean>` for `ruleAsync()`) that says if the rule passed. The function will receive two contextual data items:

* Data one level _up_ from the property (the property's parent)
* Data from the root of the form

 Having these pieces of data available allows you to use any property in the form within your logic. `rule()` and `ruleAsync()` can also take an optional second parameter that can further configure the rule, namely defining the rule's [dependency properties][link-dependency-properties].
 
 Here is pseudo example:
 
 ```typescript
 builder.rule((address, person) => {
    return address.city == "Los Angeles" && person.age == 30;
  }, { 
  dependencyProperties: ['depPropertyName'] 
 }
 ```

#### Rule Group

Rule groups are created by using `ruleGroup()` from `ModelSettingsBuilder`, which takes an array of rule sets. Remembering that a rule set can be either a rule or a rule group, this means that rule groups can be nested infinitely, allowing for ultimate control and flexibility. `ruleGroup()` can also take an optional second parameter that can further configure the rule group, namely whether all the rule sets must pass in order for the group itself to pass.

 Here is pseudo example:
 
 ```typescript
builder.ruleGroup([
  // builder.rule()...
  // builder.ruleGroup()...
], {
  resultRequirements: ResultsPassRequirement.AllPass
});
 ```

### Example

Let's look at a scenario and create some rules and rule groups:

> You are willing to show a rental apartment to a potential renter if they meet these requirements:
> * Not a convicted felon 
> * **AND**
>     * Has good credit score, no pets, and does not smoke
>     * **OR**
>     * Has full year rent payment upfront



Here is how this logic would be expressed in a [model setting][link-model-settings] using rules and rule groups:

```typescript
// model representing our data
interface RentalApartment {
  // determines if the rental is shown
  show: boolean;

  convictedFelon: boolean;
  pets: boolean;
  smokes: boolean;
  goodCreditScore: boolean;
  fullYearRentPayment: boolean;
}

const settings = AdhocModelSettings.create<RentalApartment>(builder => {
  return [
    builder.property('show', prop => {
      prop.valid.push(builder.validTest<RentalApartment>(
        'Cannot show rental.',
        builder.ruleGroup(
          [
            // not convicted fellon
            builder.rule(x => !x.convictedFelon, { dependencyProperties: ['convictedFelon'] }),
            builder.ruleGroup(
              [
                // has full year's rent
                builder.rule(x => x.fullYearRentPayment, { dependencyProperties: ['fullYearRentPayment'] }),
                builder.ruleGroup(
                  [
                    // has good credit score
                    builder.rule(x => x.goodCreditScore, { dependencyProperties: ['goodCreditScore'] }),
                    // no pets
                    builder.rule(x => !x.pets, { dependencyProperties: ['pets'] }),
                    // non-smoker
                    builder.rule(x => !x.smokes, { dependencyProperties: ['smokes'] })
                  ],
                  { resultRequirements: ResultsPassRequirement.AllPass }
                )
              ],
              { resultRequirements: ResultsPassRequirement.AnyPass })
          ],
          { resultRequirements: ResultsPassRequirement.AllPass })
      ));
    }),
    builder.property('convictedFelon'),
    builder.property('pets'),
    builder.property('smokes'),
    builder.property('goodCreditScore'),
    builder.property('fullYearRentPayment')
  ];
});
```

<!-- LINKS -->
[link-tests]:https://github.com/cknightdevelopment/ng-form-rules/wiki/tests
[link-model-settings]:https://github.com/cknightdevelopment/ng-form-rules/wiki/model-settings
[link-dependency-properties]:https://github.com/cknightdevelopment/ng-form-rules/wiki/dependency-properties