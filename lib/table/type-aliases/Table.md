[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/table](../README.md) / Table

# Type Alias: Table\<TableType\>

> **Table**\<`TableType`\>: `object`

Defined in: [lib/table.ts:19](https://github.com/gavinhsmith/simpledb/blob/48c333a0cd0bdaa106a0ba5f1db8e40a3a51a3e9/src/module/lib/table.ts#L19)

## Type Parameters

• **TableType** *extends* [`TableEntry`](../../types/type-aliases/TableEntry.md)

## Type declaration

### add()

> `readonly` **add**: (`entry`) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ProcessedTableEntry`](../../types/type-aliases/ProcessedTableEntry.md)\<`TableType`\>\>

Adds a new entry to the table.

#### Parameters

##### entry

`TableType`

The entry data to add.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ProcessedTableEntry`](../../types/type-aliases/ProcessedTableEntry.md)\<`TableType`\>\>

A promise that resolves into the added data, or rejects if an error occurs.

### all()

> `readonly` **all**: \<`FetchedColumns`\>(...`columns`) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`RestrictedTableEntry`](../../types/type-aliases/RestrictedTableEntry.md)\<`TableType`, `FetchedColumns`\>[]\>

Gets all entries in the table.

#### Type Parameters

• **FetchedColumns** *extends* [`TableEntryKeys`](../../types/type-aliases/TableEntryKeys.md)\<[`TableEntry`](../../types/type-aliases/TableEntry.md)\>

#### Parameters

##### columns

...`FetchedColumns`[]

A list of columns to get. Defaults to all columns if empty.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`RestrictedTableEntry`](../../types/type-aliases/RestrictedTableEntry.md)\<`TableType`, `FetchedColumns`\>[]\>

A promise that resolves into all table entries, or rejects if an error occurs.

### columns()

> `readonly` **columns**: () => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`[]\>

Gets a list of all columns in the table.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`[]\>

A promise that resolves into a string array, or rejects if an error occurs.

### create()

> `readonly` **create**: (`column`, `type`) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Creates a new column on the table.

#### Parameters

##### column

`string`

The name of the column.

##### type

[`DataType`](../../convert/type-aliases/DataType.md)

The DataType of the column.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

A promise that resolves when the column is created, or rejects if an error occurs.

### delete()

> `readonly` **delete**: (`column`, `value`) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Deletes all entries from the table where a key equals a value.

#### Parameters

##### column

`string`

The column in which to check the data from.

##### value

`unknown`

The value in which to look for.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

A promise that resolves when successful, or rejects if an error occurs.

### drop()

> `readonly` **drop**: (`column`) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Drops a column from the table.

#### Parameters

##### column

`string`

The name of the column.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

A promise that resolves when the column is dropped, or rejects if an error occured.

### get()

> `readonly` **get**: \<`FetchedColumns`\>(`columns`, `filter`?) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`RestrictedTableEntry`](../../types/type-aliases/RestrictedTableEntry.md)\<`TableType`, `FetchedColumns`\>[]\>

Gets entries from the table.

#### Type Parameters

• **FetchedColumns** *extends* [`TableEntryKeys`](../../types/type-aliases/TableEntryKeys.md)\<[`TableEntry`](../../types/type-aliases/TableEntry.md)\>

#### Parameters

##### columns

`FetchedColumns`[]

A list of columns to get. Defaults to all columns if empty.

##### filter?

[`FilterFunction`](../../types/type-aliases/FilterFunction.md)\<[`RestrictedTableEntry`](../../types/type-aliases/RestrictedTableEntry.md)\<`TableType`, `FetchedColumns`\>\>

The predefined filter tag or filter function to use. Defaults to `"ALL"`.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`RestrictedTableEntry`](../../types/type-aliases/RestrictedTableEntry.md)\<`TableType`, `FetchedColumns`\>[]\>

A promise that resolves into the requested table entries, or rejects if an error occurs.

### has()

> `readonly` **has**: (`column`) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

Checks if a column exists.

#### Parameters

##### column

`string`

The column to check.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

A promise that resolves to a boolean, or rejects if an error occurs.

### toString()

> `readonly` **toString**: () => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

Gets a string representation of the table.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

A promise that resolves into a string, or rejects if an error occurs.

### update()

> `readonly` **update**: (`column`, `equals`, `values`) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`TableType`[]\>

Updates an entry in the table.

#### Parameters

##### column

`string`

The column that contains the value to check if equals.

##### equals

[`Primative`](../../convert/type-aliases/Primative.md)\<[`SQLType`](../../convert/type-aliases/SQLType.md)\>

The value that will be equal in any entry we want to effect.

##### values

[`Partial`](https://www.typescriptlang.org/docs/handbook/utility-types.html#partialtype)\<`TableType`\>

The values to update the entries with.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`TableType`[]\>

A promise that resolves into the updated entries.
