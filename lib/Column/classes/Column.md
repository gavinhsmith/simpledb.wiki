[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/column](../README.md) / Column

# Class: Column\<ColumnType, TableType\>

Defined in: lib/column.ts:9

A Column within a Table.

## Type Parameters

• **ColumnType**

The type of data in this column.

• **TableType** *extends* [`TableEntry`](../../types/type-aliases/TableEntry.md)

## Constructors

### new Column()

> **new Column**\<`ColumnType`, `TableType`\>(`wrapper`, `name`, `table`): [`Column`](Column.md)\<`ColumnType`, `TableType`\>

Defined in: lib/column.ts:23

Constructs a Column.

#### Parameters

##### wrapper

[`default`](../../wrapper/classes/default.md)

The SQLite3 reference from the Database.

##### name

`string`

The name of the column.

##### table

[`Table`](../../table/classes/Table.md)\<`TableType`\>

The column's parent table.

#### Returns

[`Column`](Column.md)\<`ColumnType`, `TableType`\>

## Methods

### all()

> **all**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`ColumnType`[]\>

Defined in: lib/column.ts:73

Gets all of the entries within the column.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`ColumnType`[]\>

All entries.

***

### exists()

> **exists**(`entry`?): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

Defined in: lib/column.ts:36

Checks if the column/an entry exists.

#### Parameters

##### entry?

`ColumnType`

The entry to check, will check if the column exists if left blank.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

A promise that resolves to a boolean, or rejects if an error occurs.

***

### get()

> **get**(`filter`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`ColumnType`[]\>

Defined in: lib/column.ts:105

Gets entries from the column.

#### Parameters

##### filter

[`FilterFunction`](../../types/type-aliases/FilterFunction.md)\<`ColumnType`\>

A method returns true for any row in the column that should be included. Defaults to all.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`ColumnType`[]\>

A promise that resolves into the entries requested.

***

### toString()

> **toString**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

Defined in: lib/column.ts:135

Gets a string representation of the column.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

A promise that resolves into a string, or rejects if an error occurs.
