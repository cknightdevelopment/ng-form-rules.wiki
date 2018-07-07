### Overview

Model settings are the top level construct in `ng-form-rules`. A model setting describes the structure and functionality of a form via the [properties][link-properties] you add to it. You will use an instance of model settings to generate a `FormGroup`, which will be initialized with all the controls, validators, async validators, etc. you configure. This generated form group is what you will use in your templates.

### Details

A model settings object is very simple, it has a name and an array of properties. There are two ways to create model settings and make them available to be used. They can either be adhoc or registered.

#### Adhoc

Adhoc settings are created by using the static `create<T>()` method from `AdhocModelSettings<T>`. This method receives as a parameter a function that takes an instance of `ModelSettingsBuilder` and returns an array of properties. `ModelSettingsBuilder` is a helper class that is used to create properties and their associated validations, tests, rules, etc. You will see `ModelSettingsBuilder` and its many features throughout the docs. 

The `create()` method returns a typed instance of model settings that can then be used to [create a form group][link-create-form] to use in your components & templates. As you may assume, the created model settings are created in an _adhoc_ fashion and are not stored anywhere to be used again.

EXAMPLE LINK

#### Registered

Registered settings are create by making a class that extends `AbstractModelSettings<T>`. This class will need to implement a function names `buildProperties()` that returns an array of properties. This class, since it extends `AbstractModelSettings<T>`, will have an instance of `ModelSettingsBuilder` named builder that can be used to create and configure your settings.

Once this class is created it gets registered by adding an entry into the providers of your Angular module. You add a provider for a token named `MODEL_SETTINGS_TOKEN` and make its value an array of new'd up instances of your model settings class(es). The constructor of your model settings class will take a string `name` parameter, which will be used as the key for making use of the registered setting later on in your code.

EXAMPLE LINK

<!-- LINKS -->
[link-properties]:https://github.com/cknightdevelopment/ng-form-rules/wiki/properties
[link-create-form]:https://github.com/cknightdevelopment/ng-form-rules/wiki/Create-form-using-model-settings