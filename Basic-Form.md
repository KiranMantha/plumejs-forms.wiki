A simple form using `@plumejs/forms` is shown below:

```typescript
import { Component, html } from '@plumejs/core';
import { FormBuilder, FormValues } from '@plumejs/forms';

@Component({
  selector: 'app-sample-form'
})
export class SampleForm {
  form = new FormBuilder({
    name: '',
    password: ''
  });

  submitForm(values: FormValues) {
    console.log(values);
  }

  render() {
    return html`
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