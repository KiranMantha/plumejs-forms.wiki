`FormBuilder` also helps to build forms with pre-populate values.


```typescript
import { Component, html } from '@plumejs/core';
import { FormBuilder, FormValues } from '@plumejs/forms';

@Component({
  selector: 'app-sample-form'
})
export class SampleForm {
  form = new FormBuilder({
    email: 'test.email@sample.com',
    password: '1234',
    checkme: true,
    option: '1',
    // This is how a multi-select values to be set. if there are no pre-filled values then set it as `options: [[]]`. in case of validations then `options: [[], [Validators.required]]`
    options: [['2', '4']]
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
         <div>
           <label>Check me</label>
           <input type="checkbox" checked=${this.form.getControl('checkme').value} ${this.form.register('checkme')}/>
         </div>
         <div>
           <label>Single Select</label>
           <select
             ${this.form.register('option')}
           >
             <option value=''>Select</option>
             <option value='1'>1</option>
             <option value='2'>2</option>
             <option value='3'>3</option>
             <option value='4'>4</option>
           </select>
         </div>
           <label>Multi Select</label>
           <select multiple
             ${this.form.register('options')}
           >
             <option value='1'>1</option>
             <option value='2'>2</option>
             <option value='3'>3</option>
             <option value='4'>4</option>
           </select>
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