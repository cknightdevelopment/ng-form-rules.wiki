:warning: Remember to **disable tracing before pushing to a production environment**

Tracing allows you to inspect actions `ng-form-rules` performs under-the-hood. This is useful when debugging, troubleshooting issues, or if you're just curious. Actions that are traced include (but are not limit to) the following:

* Initialization of model settings
* Creation of and updates to form controls
* Syncronous property tests results (validity and editability)
* Asyncronous property test results (validity and editability)

To enable tracing for `ng-form-rules` you need to add `TRACE_SETTINGS_TOKEN` with a value of `true` to the providers of your Angular module.

```typescript
...
import { FormRulesModule, TRACE_SETTINGS_TOKEN } from 'ng-form-rules';

@NgModule({
  // regular module setup...
  
  providers: [
    // provide the TRACE_SETTINGS_TOKEN with a value of true
    { provide: TRACE_SETTINGS_TOKEN, useValue: true },
  ],
})
export class AppModule { }
```