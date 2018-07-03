## API
Property | Description | Type | Default
--------  | -----------  | ----- | -----
`className` | Custom button style | string | -
`has_effect` | Whether to show on click effect/animation | boolean | -
`id` | Sets the button `id` attribute | string | -
`is_disabled` | Sets the button `disabled` attribute to disabled | boolean | -
`onClick` | Callback function for when the button is clicked | function() | -
`text` | Sets the button text | string | -

## How to use

```js
function onClick(e) {
    console.log('Hello there');
}

<Button
    id='button'
    has_effect={true}
    is_disabled={false}
    onClick={onClick}
    text={'Click me'}
/>
 
```

