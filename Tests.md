### Overview

Tests dictate if a [property][link-properties] is valid and/or editable. If you want logic controlling a form control's validity or editability you will add tests to its corresponding property. A property has two arrays of tests, validity tests and editability tests. 

### Details

Each test has a `check` rule set and an optional `condition` rule set (we have an [entire page covering rule sets][link-rule-sets]). The `check` rule set determines if the test passes, and the `condition` rule set determines if the `check` rule set should be executed at all. If the `condition` rule set does not pass, then the `check` rule set will not be executed and will automatically pass. 

You can also provide a name and a message (for validation tests only) for your tests. These will be used by Angular reactive forms when a property's form control fails validation. The `errors` object for the form control will use the name and message for the failed test(s). Here is an example of what the `errors` object could look like for a property's control:

```javascript
{
  "ngFormRules": {
    "message": "My message.", // message of the first test that failed
    "failed": {
      "myTestName": { // name of test
        "message": "My message." // message of test
      },
      "myOtherTestName": { // name of another test
        "message": "My other message." // message of another test
      }
    }
  }
}
```

:information_source: If you do not provide a name for a test it will be named either `"validTestX"` or `"editTestX"`, where `X` is the ordinal number of the test (e.g. `"validTest0"`)

### Creating tests

:zap: [View example][sb-tests] :zap:

Tests are created by using one of the test creation functions from `ModelSettingsBuilder`:

* `validTest<T>()`
* `validNamedTest<T>()`
* `editTest<T>()`
* `editNamedTest<T>()`

Each of these functions take as parameters a _check_ rule set and an optional _condition_ rule set. The valid test creation functions also take a message parameter, and the _named versions_ of the functions take a name parameter.

Here are some psuedo-code examples:

```typescript
builder.validTest<Person>('My message', checkRuleSet, conditionRuleSet)
builder.validNamedTest<Person>('my-name', 'Name is required', checkRuleSet, conditionRuleSet)
builder.editTest<Person>(checkRuleSet, conditionRuleSet)
builder.editNamedTest<Person>('my-name', checkRuleSet, conditionRuleSet)
```

<!-- LINKS -->
[link-properties]: https://github.com/cknightdevelopment/ng-form-rules/wiki/properties
[link-rule-sets]: https://github.com/cknightdevelopment/ng-form-rules/wiki/rule-sets
[sb-tests]:https://stackblitz.com/edit/ngfr-tests?file=src%2Fapp%2Fapp.component.ts