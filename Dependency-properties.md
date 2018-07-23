### Overview

The validity or editability of a [property][link-properties] often depends upon the values of other data in the form. For example, a user may be allowed to sign up for email notifications only if they have an email address. When a rule's dependency property has a value change, this triggers the rule's [test][link-tests] to be executed. This results in the given property's validity or editability being re-evaluated.

### Setting dependency properties

:zap: [View example][sb-dependency-properties] :zap:

Dependency properties are configured by setting the `dependencyProperties` array on the options object when creating a rule.

```typescript
builder.rule(
  x => { /* ...my rule function... */ }, {
  // this rule depends on the 'age' and 'birthDate' properties at the same level
  dependencyProperties: ['age', 'birthDate']
})
```

`dependencyProperties` is array of strings where each value is a _relative path_ to a property that the rule depends on.

### Configuring dependency properties at different levels

Dependency properties can be located anywhere in the form in relation to the _dependent_ property (e.g. same level, child property, parent property, etc.). You can handle all these scenarios via some simple relative path syntax:

* `age` - target the `age` property at the same level
* `../age` -  go _up_ a level and target the `age` property
* `/age` -  start at the _root_ of the form and target the `age` property
* `friends.0.age` - target the `age` property of the first item in the `friends` array

This syntax may be better understood within the context of an example. Given the following data models we can set up some dependencies at different levels.

```typescript
interface Person {
  name: string;
  age: number;
  cars: Car[];
  job: Job;
}

interface Car {
  make: string;
}

interface Job {
  title: string;
}
```

#### Same level dependency
Person name depends on person age: `dependencyProperties: ['age']`

#### Child (non-array item) dependency
Person name depends on job title: `dependencyProperties: ['job.title']`

#### Child (array item) dependency
Person name depends on the first car's make: `dependencyProperties: ['cars.0.make']`

#### Parent dependency
Job title depends on person name: `dependencyProperties: ['../name']` or `dependencyProperties: ['/name']`

#### Other dependency
Car array item's make depends on job title: `dependencyProperties: ['../job.title']` or `dependencyProperties: ['/job.title']`


<!-- LINKS -->
[link-properties]: https://github.com/cknightdevelopment/ng-form-rules/wiki/Properties
[link-tests]: https://github.com/cknightdevelopment/ng-form-rules/wiki/tests
[sb-dependency-properties]:https://stackblitz.com/edit/ngfr-dependency-properties?file=src%2Fapp%2Fapp.component.ts