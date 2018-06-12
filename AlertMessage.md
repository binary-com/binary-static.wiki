## API
Property | Description | Type
--------  | -----------  | -----
`type` | Type of alert style, options: `error`, `success`, `info`, `warning` | string
`message` | Display text | string
`onClose` | Callback when alert is closed | Function

## How to use
```js
    <AlertMessage
        type='error'
        message='This is danger'
        onClose={() => {console.log('onClose has been called')}}
    />
```
