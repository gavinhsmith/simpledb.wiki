[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/table](../README.md) / Table

# Class: Table\<TableType\>

Defined in: lib/table.ts:19

A Table within a Database.

## Type Parameters

• **TableType** *extends* [`TableEntry`](../../types/type-aliases/TableEntry.md)

## Constructors

### new Table()

> **new Table**\<`TableType`\>(`wrapper`, `name`, `types`): [`Table`](Table.md)\<`TableType`\>

Defined in: lib/table.ts:34

Constructs a Table.

#### Parameters

##### wrapper

[`default`](../../wrapper/classes/default.md)

The SQLite3 reference from the Database.

##### name

`string`

The name of the table.

##### types

[`ExtendedTypeList`](../../extended/type-aliases/ExtendedTypeList.md) = `{}`

Any extended types that need to be processed.

#### Returns

[`Table`](Table.md)\<`TableType`\>

## Properties

### name

> `readonly` **name**: `string`

Defined in: lib/table.ts:23

The name of the table.

***

### types

> `readonly` **types**: [`ExtendedTypeList`](../../extended/type-aliases/ExtendedTypeList.md)

Defined in: lib/table.ts:25

A list of extended types that need to be processed.

## Methods

### add()

> **add**(`entry`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ProcessedTableEntry`](../../types/type-aliases/ProcessedTableEntry.md)\<`TableType`\>\>

Defined in: lib/table.ts:245

Adds a new entry to the table.

#### Parameters

##### entry

`TableType`

The entry data to add.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`ProcessedTableEntry`](../../types/type-aliases/ProcessedTableEntry.md)\<`TableType`\>\>

A promise that resolves into the added data, or rejects if an error occurs.

***

### all()

> **all**\<`FetchedColumns`\>(`columns`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`RestrictedTableEntry`](../../types/type-aliases/RestrictedTableEntry.md)\<`TableType`, `FetchedColumns`\>[]\>

Defined in: lib/table.ts:174

Gets all entries in the table.

#### Type Parameters

• **FetchedColumns** *extends* [`TableEntryKeys`](../../types/type-aliases/TableEntryKeys.md)\<`TableType`\>

The list of column keys avaliable.

#### Parameters

##### columns

A list of columns to get. Defaults to all columns if empty.

`null` | `FetchedColumns`[]

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`RestrictedTableEntry`](../../types/type-aliases/RestrictedTableEntry.md)\<`TableType`, `FetchedColumns`\>[]\>

A promise that resolves into all table entries, or rejects if an error occurs.

***

### column()

> **column**\<`ColumnType`\>(`column`): [`Column`](../../column/classes/Column.md)\<`ColumnType`, `TableType`\>

Defined in: lib/table.ts:78

Gets a Column instance from the table.

#### Type Parameters

• **ColumnType**

The type of data that is in the column.

#### Parameters

##### column

`string`

The name of the column.

#### Returns

[`Column`](../../column/classes/Column.md)\<`ColumnType`, `TableType`\>

An instance that can do operations.

***

### columns()

> **columns**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Column`](../../column/classes/Column.md)\<keyof `TableType`, `TableType`\>[]\>

Defined in: lib/table.ts:86

Gets a reference to all columns of the table.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Column`](../../column/classes/Column.md)\<keyof `TableType`, `TableType`\>[]\>

All columns within the table.

***

### create()

> **create**\<`ColumnType`\>(`column`, `type`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Column`](../../column/classes/Column.md)\<`ColumnType`, `TableType`\>\>

Defined in: lib/table.ts:114

Creates a new column on the table.

#### Type Parameters

• **ColumnType**

The type of data that is in the column.

#### Parameters

##### column

`string`

The name of the column.

##### type

[`DataType`](../../convert/type-aliases/DataType.md)

The DataType of the column.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Column`](../../column/classes/Column.md)\<`ColumnType`, `TableType`\>\>

A promise that resolves into a Column instance, or rejects if an error occurs.

***

### delete()

> **delete**(`column`, `value`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Defined in: lib/table.ts:277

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

***

### drop()

> **drop**(`column`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Defined in: lib/table.ts:145

Drops a column from the table.

#### Parameters

##### column

`string`

The name of the column.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

A promise that resolves when the column is dropped, or rejects if an error occured.

***

### exists()

> **exists**(`column`?): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

Defined in: lib/table.ts:51

Checks if the table/a column exists.

#### Parameters

##### column?

`string`

The column to check, will check if the table exists if left blank.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

A promise that resolves to a boolean, or rejects if an error occurs.

***

### get()

> **get**\<`FetchedColumns`\>(`columns`, `filter`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`RestrictedTableEntry`](../../types/type-aliases/RestrictedTableEntry.md)\<`TableType`, `FetchedColumns`\>[]\>

Defined in: lib/table.ts:216

Gets entries from the table.

#### Type Parameters

• **FetchedColumns** *extends* [`TableEntryKeys`](../../types/type-aliases/TableEntryKeys.md)\<`TableType`\>

The list of column keys avaliable.

#### Parameters

##### columns

A list of columns to get. Defaults to all columns if empty.

`null` | `FetchedColumns`[]

##### filter

[`FilterFunction`](../../types/type-aliases/FilterFunction.md)\<[`RestrictedTableEntry`](../../types/type-aliases/RestrictedTableEntry.md)\<`TableType`, `FetchedColumns`\>\> = `"ALL"`

The predefined filter tag or filter function to use. Defaults to `"ALL"`.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`RestrictedTableEntry`](../../types/type-aliases/RestrictedTableEntry.md)\<`TableType`, `FetchedColumns`\>[]\>

A promise that resolves into the requested table entries, or rejects if an error occurs.

***

### toString()

> **toString**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

Defined in: lib/table.ts:294

Gets a string representation of the table.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

A promise that resolves into a string, or rejects if an error occurs.
