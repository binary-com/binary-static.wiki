## DataTable
Stateful component. Inspired by [Ant table API](https://ant.design/components/table/#How-To-Use).

#### Props:
- `dataSource` (array of all row objects)
- `columns` (array of objects that configure columns)
- `has_fixed_header` (bool that controls fixed header)
- `footer` (object where key is `[dataIndex]`, and value is content)


> `dataSource` prop value example:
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
```
> `footer` prop value example:
```js
const footer = {
    second_name: 'some text here'
};
```
> `columns` prop value example:
```js
const columns = [
            {
                title: 'Name',
                dataIndex: 'name',
            },
            {
                title: 'Second name',
                dataIndex: 'second_name',
                renderCell: (data, dataIndex, transaction) => {
                    // do anything with the table cell
                    return <td className={dataIndex} key={dataIndex}>{data}!!!</td>
                }
            },
        ];
```
> Each column object can have optional `renderCell` function, that will be used to generate table cells for this column. Function should return a `td` element and will be passed the following parameters:
> - `data` (string for this cell, same as `transaction[dataIndex]`)
> - `dataIndex` (the same you have passed)
> - `transaction` (whole transaction/row object)
