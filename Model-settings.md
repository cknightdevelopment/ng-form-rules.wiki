### Overview

Model settings are the top-level construct in `ng-form-rules`, which describes the structure and functionality of an Angular reactive form. You will use a model settings instance to create a `FormGroup` that will be initialized with controls, validators, async validators, etc. according to the [properties][link-properties] you add to your model settings. This form group can then be used in your components and templates.

### Details

A model settings object is very simple, it just has a name and an array of properties. There are two ways to create model settings; adhoc and registered. There is no difference at all in the model settings, it is just two different ways to create them. At the end of the day you will have an instance of `AbstractModelSettings<T>` that you will use to [create a form group][link-create-form] to put in your components and templates. Below are more details covering the different ways to create model settings.

#### Adhoc

:zap: [View example][sb-adhoc] :zap:

Adhoc model settings are created by calling the static `create<T>()` function from `AdhocModelSettings<T>`. It will take a function as a parameter, which receives an instance of `ModelSettingsBuilder` and returns an array of properties. `ModelSettingsBuilder` is a helper class that is used to create [properties][link-properties] and their associated [tests][link-test], [rule sets][link-rule-sets], etc.

#### Registered

:zap: [View example][sb-registered] :zap:

Registered model settings are created by making a class that extends `AbstractModelSettings<T>`. Your class will need to implement a function named `buildProperties()` that returns an array of properties. Your class, since it extends `AbstractModelSettings<T>`, will have an instance of `ModelSettingsBuilder` named `builder` that it can use configure your model settings.

Once this class is created you register it by adding an entry into the providers of your Angular module. You add a provider for a token named `MODEL_SETTINGS_TOKEN` and make its value an array of instantiated instances of your model settings class(es). The constructor of your model settings class will take a string `name` parameter, which will be used as the key for accessing the registered setting anywhere in your code. You can retrieve the registered model setting by calling `getModelSettings<T>()` from `ReactiveFormsRuleService` with the name you registered under.




<!-- LINKS -->
[link-properties]:https://github.com/cknightdevelopment/ng-form-rules/wiki/properties
[link-test]:https://github.com/cknightdevelopment/ng-form-rules/wiki/tests
[link-rule-sets]:https://github.com/cknightdevelopment/ng-form-rules/wiki/rule-sets
[link-create-form]:https://github.com/cknightdevelopment/ng-form-rules/wiki/Create-form-using-model-settings
[sb-adhoc]:https://stackblitz.com/edit/ngfr-adhoc-settings?file=src%2Fapp%2Fapp.component.ts
[sb-registered]:https://stackblitz.com/edit/ngfr-registered-settings?file=src%2Fapp%2Fapp.module.ts