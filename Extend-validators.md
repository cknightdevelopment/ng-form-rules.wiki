### Overview

`ng-form-rules` aims to integrate seamlessly with [Angular reactive forms][link-angular-reactive-forms] and never block you from getting your work done. While `ng-form-rules` can handle most scenarios and use cases we also know that that every project has unique requirements and constraints. We leave the door open for your to extend the functionality as you need it. This entails allowing you to manipulate the `FormGroup` we create.

### Extending validators

:zap: [View example][sb-extend-validators] :zap:

You can add custom (or Angular's built in) validators alongside ones created by `ng-form-rules` based on your model settings by calling `extendValidator()` or `extendAsyncValidator()` from `ReactiveFormsRuleService`. Simply pass these functions the form control you want to extend the validators for and the validators you want to add.

<!-- LINKS -->
[link-angular-reactive-forms]: https://angular.io/guide/reactive-forms
[sb-extend-validators]:https://stackblitz.com/edit/ngfr-extend-validators?file=src%2Fapp%2Fapp.component.ts