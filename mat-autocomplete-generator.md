### Example: [stackblitz](https://stackblitz.com/edit/dnd-mat-autocomplete-generator-4bipbe)

install:
```bash
npm install --save @dnd-system/dnd-libs@latest
```

app.module.ts:
````typescript
import { DndMaterialModule } from '@dnd-system/dnd-libs';
...
@NgModule({

  imports: [
    ...
    DndMaterialModule,
    ...
  ]
````
app.component.ts:
```typescript
...
export class AppComponent {
  ...
  inputName = "Start typing"
  options = [
    { name: 'Mary', value: 'value1' },
    { name: 'Shelley', value: 'value2' },
    { name: 'Igor', value: 'value3' },
    { name: 'Option4', value: 'value4' },
    { name: 'Option5', value: 'value5' },
    { name: 'option6', value: 'value6' }
  ];

  localFunction(selected: any) {
    console.log(selected);
  }
  ...
}
...
```
app.component.html:
```html
<lib-dnd-mat-autocomplete-generator 
[placeholder]="inputName" 
[optionsArray]="options" 
(returnedValue)="localFunction($event)"
></lib-dnd-mat-autocomplete-generator>
```
Another options:
```html
[placeholder]="inputName" // text to show in placeholder, default "Autocomplete Placeholder"
[optionsArray]="options" // needed, array of name's and values
[consoleLog]="true" // default "false" | show console.log
```
