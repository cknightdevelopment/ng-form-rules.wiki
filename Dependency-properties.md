### Overview

The validity or editability of a property often depends upon the values of other properties in the form. For example, a user can only sign up for email notifications if they have an email address in their profile. `ng-form-rules` allows you to assign dependency propert(ies) at the rule that can depend upon properties in any area of the form (same level, child property, parent property, etc.).

When the value of a dependency property changes, it triggers that rule's test to be processed. This in turn re-evaluates the property's validity or editability.

### Types of dependency properties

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

#### Same Level
Name depends on age
* `age`

#### Child (non-array item)
Name depends on job title
* `job.title`

#### Child (array item)
Name depends on first car's make
* `cars.0.make`

#### Parent
Job title depends on name
* `../name`
* `/name`

#### Other
Car array item make depends on job title
* `../job.title`
* `/job.title`

### Show me the code

```typescript
const settings = AdhocModelSettings.create<Person>(builder => {
  return [
    builder.property('name', nameProp => {
      nameProp.valid.push(builder.validTest(
        'Error message',
        builder.rule(x => !x.name, {
          dependencyProperties: ['age', 'job.title', 'cars.0.make']
        })
      ));
    }),
    builder.property('age'),
    builder.property('cars', carsProp => {
      carsProp.arrayItemProperty = builder.arrayItemProperty<Car>(carProp => {
        carProp.valid.push(builder.validTest(
          'Error message',
          builder.rule(x => !x, {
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
            builder.rule(x => !x, {
              dependencyProperties: ['../name'] // or '/name'
            })
          ));
        })
      ];
    })
  ];
});
```