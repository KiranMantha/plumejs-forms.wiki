The latest forms package comes with another powerful api `FieldArray`. With `FieldArray` we can create dynamic forms.

Example:
------------
```javascript
import { Component, html } from '@plumejs/core';
import { FormBuilder, FieldArray, Validators } from '@plumejs/forms';

@Component({
  selector: 'app-sample-field-array',
  styles: `.record {
    display: flex;
    gap: 5px;
    align-items: flex-end;
  }
  .record > div {
    position: relative;
  }
  .mt-10 {
    margin-top: 10px;
  }
  .mb-10 {
    margin-bottom: 10px;
  }
  .abs {
    position: absolute;
  }`
})
class SampleFormFieldArray {
  emptyRecord = {
    name: '',
    fromDate: [
      '',
      [
        {
          rule: Validators.required,
          message: 'From date is required'
        }
      ]
    ],
    toDate: ''
  };

  form = new FormBuilder({
    employment: new FieldArray([this.emptyRecord])
  });

  get employment() {
    return this.form.getControl('employment');
  }

  renderRecordActions(index) {
    return html`
      <div>
        <button type="button" onclick=${() => {
          console.log('add record');
          this.employment.append(this.emptyRecord);
        }}>Add</button>
        ${
          index > 0
            ? html`<button type="button" onclick=${() => {
                console.log('delete record');
                this.employment.remove(index);
              }}>Delete</button>`
            : ''
        }
      </div>
    `;
  }

  render() {
    return html` <div>
      <h2>Employment Details</h2>
      <form class="parent" onsubmit=${(e) => {
        this.form.handleSubmit(e, (values) => {
          console.log(values);
          console.log(this.form);
        });
      }}>
        ${this.employment.controls.map((fields, index) => {
          return html`
            <div class='record mb-10'>
              <div key='${fields[0].indexedName}'>
                <label for='${fields[0].indexedName}'>${fields[0].name}</label>
                <input type="text" ${fields[0].control.register()}/>
              </div>
              <div key='${fields[1].indexedName}'>
                <label for='${fields[1].indexedName}'>${fields[1].name}</label>
                <input type="date" ${fields[1].control.register()}/>
                <span class='abs'>${fields[1].control.errorMessage}</span>
              </div>
              <div key='${fields[2].indexedName}'>
                <label for='${fields[2].indexedName}'>${fields[2].name}</label>
                <input type="date" ${fields[2].control.register()}/>
              </div>
              ${this.renderRecordActions(index)}
            </div>
          `;
        })}
        <div class="mt-10">
          <button type="submit">Submit details</button>
        </div>
      </form>
    </div> `;
  }
}

@Component({
  selector: 'app-root'
})
class App {
  render() {
    return `<app-sample-field-array></app-sample-field-array>`
  }
}
```