# DataTable
Inspired by [Ant table API](https://ant.design/components/table/#How-To-Use).

### `DataTable` API
Property | Description | Type | Default
--------  | -----------  | ----- | -----
`data_source` | Array of all row objects | object[] | -
`columns` | Array of objects that configure columns | object[] | -
`footer` | Object with `[dataIndex]: 'text'` key-value pairs | object | -
`has_fixed_header` | Bool that controls fixed header | boolean | false
`is_full_width` | Applies max width styling to the table. Content is bounded by `$MAX_CONTAINER_WIDTH` sass constant, but row and header backgrounds span full width. | boolean | false


### How to use `DataTable`

```js
const data_source = [
    {
        name: 'Bob',
        second_name: 'Marly',
    },
    {
        name: 'Rick',
        second_name: 'Sanches',
    },
];

const columns = [
    {
        title: 'Name',
        dataIndex: 'name',
    },
    {
        title: 'Second name',
        dataIndex: 'second_name',

        // optional render cell function
        renderCell: (data, dataIndex, transaction) => {
            // data - cell's text value (transaction[dataIndex])
            // dataIndex - column's dataIndex ('second_name' in this case)
            // transaction - row object
            // return a modified <td>

            return <td className={dataIndex} key={dataIndex}>{data}!!!</td>
        }
    },
];

const footer = {
    second_name: 'second name footer text'
};

<DataTable
    dataSource={data_source}
    columns={columns}
    footer={footer}
/>

```

# CardList
### `CardList` API
Property | Description | Type | Default
--------  | -----------  | ----- | -----
`data_source` | Array of all row objects | object[] | -
`Card` | React component that is passed values from `data_source[i]` as props. | component | -