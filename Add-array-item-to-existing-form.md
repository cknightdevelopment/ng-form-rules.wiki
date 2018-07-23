### Overview

When working with arrays inside a form you will often want to add/push items to the array. When working with a [form that was created from model settings][link-create-form] you will want the new array items to be _integrated_ with those model settings. 

### Details

:zap: [View example][sb-add-array-item] :zap: 

You can add an item to a array and have it take on your model setting configuration by calling `addArrayItemPropertyControl()` on `ReactiveFormsRuleService`. This function takes 4 parameters (2 optional):

1. `property` - Instance of the `ArrayItemProperty<T>` for the array item you are adding. This can be retrieved by getting the property you are wanting from an instance of the model settings being used by the form.
2. `parentFormArray` - `FormArray` instance you want the array item added to
3. (optional) `initialValue` - Initial value for the array item
4. (optional) `options` - Additional options controlling how the array item is added. Currently just the index you want to insert at (default is at the end of the array)

:information_source: We will take care of adjusting any value change subscriptions for dependency properties (e.g. if you have a dependency property on the 3rd item of an array)

<!-- LINKS -->
[link-create-form]:https://github.com/cknightdevelopment/ng-form-rules/wiki/Create-form-using-model-settings
[sb-add-array-item]:https://stackblitz.com/edit/ngfr-add-array-item?file=src%2Fapp%2Fapp.component.ts