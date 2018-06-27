### Overview

The validity or editability of a property will often depend upon the values of other properties in the form. For instance, a user might be allowed to sign up for email notifications only if they have an email address. `ng-form-rules` allows you to set dependency properties at the rule level. These dependency properties can be at any location in the form in relation to the property that depends on it (e.g. same level, child property, parent property, etc.).

When the value of a rule's dependency property changes, it triggers that rule's test to be executed. This in turn re-evaluates the given property's validity or editability.

### Setting dependency properties

Dependency properties are set for rules by providing the `dependencyProperties` on the options when creating a rule.

```typescript
builder.rule(x => /* rule function... */, {
  // this rule depends on the 'age' and 'birthDate' properties at the same level
  dependencyProperties: ['age', 'birthDate']
})
```

`dependencyProperties` is just an array of strings where each value is a dependency property relative to the property that the rule is for.

### Configuring dependency properties at different levels

Dependency properties could be anywhere in the form, not always at the same level of the property that depends on it. `ng-form-rules` allows you to target properties anywhere in the form via some simple syntax:

* `age` - target the `age` property at the same level
* `../age` -  go _up_ a level and target the `age` property
* `/age` -  start at the _root_ of the form and target the `age` property
* `friends.0.age` - target the `age` property of the first item in the `friends` array

These syntax helpers may be better understood within the context of an example. Given the following data models we can set up some dependencies at different levels.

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
If name depends on age: `dependencyProperties: ['age']`

#### Child (non-array item) dependency
If name depends on job title: `dependencyProperties: ['job.title']`

#### Child (array item) dependency
If name depends on first car's make: `dependencyProperties: ['cars.0.make']`

#### Parent dependency
If job title depends on name: `dependencyProperties: ['../name']` or `dependencyProperties: ['/name']`

#### Other dependency
If car array item make depends on job title: `dependencyProperties: ['../job.title']` or `dependencyProperties: ['/job.title']`

#### Setting the dependency properties in code

```typescript
const settings = AdhocModelSettings.create<Person>(builder => {
  return [
    builder.property('name', nameProp => {
      nameProp.valid.push(builder.validTest(
        'Error message',
        builder.rule(x => /* rule function... */, {
          dependencyProperties: ['age', 'job.title', 'cars.0.make']
        })
      ));
    }),
    builder.property('age'),
    builder.property('cars', carsProp => {
      carsProp.arrayItemProperty = builder.arrayItemProperty<Car>(carProp => {
        carProp.valid.push(builder.validTest(
          'Error message',
          builder.rule(x => /* rule function... */, {
            dependencyProperties: ['../job.title'] // or '/job.title'
          })
        ));
      });
    }),
    builder.property('job', jobProp => {
      jobProp.properties = [
        builder.property<Job>('title', makeProp => {
          makeProp.valid.push(builder.validTest(
            'Error message',
            builder.rule(x => /* rule function... */, {
              dependencyProperties: ['../name'] // or '/name'
            })
          ));
        })
      ];
    })
  ];
});
```