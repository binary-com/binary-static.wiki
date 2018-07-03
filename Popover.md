## API
Property | Description | Type | Default
--------  | -----------  | ----- | -----
`alignment` | Sets the position of the popover. There are 7 alignment options available: `bottom` `right` `left` `top-right` `top-left` `botton-right` `bottom-left`. No need to explicitly sets `alignment='top'` for top alignment | string | 'top'
`subtitle` | Sets the popover subtitle/content | string | -
`title` | Sets the popover title | boolean | -

## How to use
```js
<Popover
    title='Title'
    subtitle='This is the content'
    alignment='top-right'
>
    <Button 
        text='Hover me' 
    />
</Popover>
```
**Note**: Please ensure to pass a child node to `Popover`


