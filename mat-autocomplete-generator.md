install:
```bash
npm install --save @dnd-system/dnd-libs
```

app.module.ts:
````typescript
import { DndMatAutocompleteGeneratorComponent } from 'projects/dnd-system/dnd-libs/src/lib/dnd-material/dnd-mat-autocomplete-generator/dnd-mat-autocomplete-generator.component';
import { DndMaterialModule } from 'projects/dnd-system/dnd-libs/src/lib/dnd-material/dnd-material.module';

...
@NgModule({
  declarations: [
    ...
    DndMatAutocompleteGeneratorComponent,
    ...
  ],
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
  options = [
    { name: 'Mary', value: 'value1' },
    { name: 'Shelley', value: 'value2' },
    { name: 'Igor', value: 'value3' },
    { name: 'Option4', value: 'value4' },
    { name: 'Option5', value: 'value5' },
    { name: 'option6', value: 'value6' }
  ];
  ...
}
...
```
app.component.html:
```html
<lib-dnd-mat-autocomplete-generator [optionsArray]="options"></lib-dnd-mat-autocomplete-generator>
```