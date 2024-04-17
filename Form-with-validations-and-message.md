In [previous example](https://github.com/KiranMantha/plumejs-forms/wiki/Form-with-validations) we saw how to provide validators to form controls. But we can also pass valildators in slightly different format to include a message for that validator as well. Please check below example:

```typescript
import { Component, html } from '@plumejs/core';
import { FormBuilder, FormValues, Validators } from '@plumejs/forms';

@Component({
  selector: 'app-sample-form'
})
export class SampleForm {
  form = new FormBuilder({
    name: ['', [
      { rule: Validators.required, message: 'Name is required' }, 
      { rule: Validators.min(3), message: 'Name should have minimum of 3 charecters' }
    ]],
    password: ['', [
      Validators.required, 
      Validators.min(3), 
      Validators.max(10), 
      Validators.pattern(/^[a-z0-9](\.?[a-z0-9]){5,}@gmail\.com$/)
    ]]
  });

  submitForm(values: FormValues) {
    if (!this.form.valid) {
      console.log(this.form.errors);
    } else {
      console.log(values);
    }
  }

  render() {
    return html`
       <pre>
          <code>${
             this.sheetForm.hasErrors ? JSON.stringify(Object.fromEntries(this.sheetForm.errors), null, 4) : null
          }</code>
        </pre>
       <form onsubmit=${(e) => { 
         this.form.handleSubmit(e, (values) => this.submitForm(values));
       }}>
         <div>
           <label>Name</label>
           <input type="text" ${this.form.register('name')}/>
           <p>${this.form.getControl('name').errorMessage}</p>
         </div>
         <div>
           <label>Password</label>
           <input type="password" ${this.form.register('password')}/>
           <p>${this.form.getControl('password').errorMessage}</p>
         </div>
         <button type='submit'>Submit</button>
       </form>
       <div>
         <pre>${this.form.submitted ? JSON.stringify(this.form.value, null, 4) : null}</pre>
       </div>
    `
  }
}
```

In above example for form control `name` we pass validators as `{ rule: ValidatorFn, message: string }` format and in html we're reading this message as `form.getControl('name').errorMessage`. With this implementation we get 2 questions. 

#### 1. What happens if we don't pass message?
Ans. If we don't pass message and simply define the validator as `{ rule: ValidatorFn }` then `form.getControl('name').errorMessage` will simply display text `error`.

#### 2. What will be the error message that will display for password field in above example?
Ans. For password field we define validators as simply an array of `ValidatorFn`. In such cases the `form.getControl(<control-name>).errorMessage` will display text `error`.

This way of declaring error messages along with validators will save writing a lot of verbose logic to display error messages conditionally. Always the control errorMessage will have either empty string or the message related to that validator. This makes system to always display relevant error message automatically.