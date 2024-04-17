Validations can be added to FormBuilder at ease. FormBuilder can accept built-in and custom validators.


```typescript
import { Component, html } from '@plumejs/core';
import { FormBuilder, FormValues, Validators } from '@plumejs/forms';

@Component({
  selector: 'app-sample-form'
})
export class SampleForm {
  form = new FormBuilder({
    name: ['', [Validators.required, Validators.min(3)]],
    password: ['', [Validators.required, Validators.min(3), Validators.max(10), Validators.pattern(/^[a-z0-9](\.?[a-z0-9]){5,}@gmail\.com$/)]]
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
         </div>
         <div>
           <label>Password</label>
           <input type="password" ${this.form.register('password')}/>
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