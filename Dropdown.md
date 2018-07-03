## API
Property | Description | Type | Default
--------  | -----------  | ----- | -----
`className` | Custom dropdown style | string | -
`is_nativepicker` | Whether to show nativepicker | boolean | -
`list` | Array of dropdown options; `objects` with `text` and `value` properties | `array\|object` | -
`name` | Sets the dropdown `name` attribute | string | -
`onChange` | Callback function for when a dropdown option is selected | function() | -
`type` | Sets the dropdown type | string | -
`value` | Sets the dropdown value | `number\|string` | -

## How to use

```js
const list = [
  {
    text: 'Apple',
    value: 'apple',
  }, 
  {
    text: 'Orange',
    value: 'orange',  
  }
];

let value = '';
function onChange(e) {
    value = e.target.value;
}

<Dropdown
    name='fruits'
    list={list}
    value={value}
    onChange={onChange}
    is_nativepicker={false}
/>
 
```

