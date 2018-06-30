### Overview

Tests dictate if a property is valid or editable. Any property you want to have functionality that controls its form control's validity or editability will have rules. A [property][link-properties] can have two collections of tests, validity tests and editability tests. 

Each test has a `check` [rule set][link-rule-sets] and an optional `condition` rule set. The `check` rule set determines if the test passes, and the `condition` rule set controls if the `check` rule set should be executed. A test can have a name to help you identify it later on, and tests used for validity will have a message for when its `check` rule set fails.

### Creating tests

Tests are created by using one of the creation methods from `ModelSettingsBuilder`: `validTest<T>()`, `validNamedTest<T>()`, `editTest<T>()`, or `editNamedTest<T>()`. These functions take a check rule set and an optional condition rule set. The valid test creation methods also take a message. The _named version_ of the test creation functions take a name for the test.

```typescript
builder.validTest<Person>('My message', checkRuleSet, conditionRuleSet)
builder.validNamedTest<Person>('my-name', 'Name is required', checkRuleSet, conditionRuleSet)
builder.editTest<Person>(checkRuleSet, conditionRuleSet)
builder.editNamedTest<Person>('my-name', checkRuleSet, conditionRuleSet)
```

### Example

TODO: PUT LINK HERE

<!-- LINKS -->
[link-properties]: https://github.com/cknightdevelopment/ng-form-rules/wiki/properties
[link-rule-sets]: https://github.com/cknightdevelopment/ng-form-rules/wiki/rule-sets