### Overview

Properties represent the controls that will be in your form. When a form group is created from a model settings instance, each property in the model setting will be generated as either a `FormControl`, `FormGroup`, or `FormArray` depending on how the property is configured. Property can be a simple type (e.g. string), complex type (e.g. a person with name and age), or an array. 

Each property will have a name, validity tests, and editability tests. If the property is a complex property, you can set it's `properties` property to an array of properties. If a property represents an array item you can assign an array item property to its `arrayItemProperty`.

### Details

Most properties are created by calling `property()` from `ModelSettingsBuilder`. This function takes the name of the property and an optional extension function. The extension function takes the newly created property as a parameter, which you can then use to manipulate it. The name of the property is strongly typed and must be the name of a property of the type for the model settings (or of it's parent property).

Properties that represent an array item does not have a name. Therefore, we use `arrayItemProperty()` from `ModelSettingsBuilder` to create an `ArrayItemProperty<T>`. This function is exactly the same except that it does not take a property name as a parameter.


#### Value change subscriptions

:information_source: You may want to first read about tests and rule sets before continuing on to this section

Sometimes when a property has a test with an asynchronous rule you do not want it to _fire_ right away. You may want to wait a certain amount of time between value changes (e.g. debounce) before the test is executed. You may also want to combine that with an option that says if the value hasn't changed after the user's edits, don't execute the test.

`ng-form-rules` allows you to have fine grain control over these options at the property level. These are set via `valueChangeOptions` on a property, and they can be set at at four different scenarios:


| Level                        | Description |
|------------------------------|-------------|
| `self.asyncValid`            | Validation triggered by the properties own value change |
| `self.edit`                  | Editability triggered by the properties own value change |
| `dependencyProperties.valid` | Validation triggered by one of the property's dependency properties |
| `dependencyProperties.edit`  | Editability triggered by one of the property's dependency properties |



