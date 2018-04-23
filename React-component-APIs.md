## DataTable
Stateful component. Inspired by [Ant table API](https://ant.design/components/table/#How-To-Use).

### Props:
- `data_source` (array of all row objects)
- `columns` (array of objects that configure columns)
- `has_fixed_header` (bool that controls fixed header)
- `footer` (object where key is `[dataIndex]`, and value is content)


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
