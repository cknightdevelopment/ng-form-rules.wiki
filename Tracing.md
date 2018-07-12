### Overview

:warning: DO NOT FORGET to **disable tracing before pushing to a production environment**

Tracing allows you to view many of the actions that `ng-form-rules` performs. This can be useful when debugging, troubleshooting issues, or if you're just curious. Actions that are traced include (but are not limit to) the following:

* Initialization of model settings
* Creation of and updates to form controls
* Syncronous property tests results (validity and editability)
* Asyncronous property test results (validity and editability)

These actions will be logged to the JavaScript console in your browser.

### How to enable tracing

To enable tracing add the `TRACE_SETTINGS_TOKEN` with a truthy value to the list of providers in your Angular module.

```typescript
...
import { FormRulesModule, TRACE_SETTINGS_TOKEN } from 'ng-form-rules';

@NgModule({
  // regular module setup...
  providers: [
    // provide the TRACE_SETTINGS_TOKEN with a truthy value
    { provide: TRACE_SETTINGS_TOKEN, useValue: true },
  ],
})
export class AppModule { }
```