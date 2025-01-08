[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/Table](../README.md) / Table

# Class: Table\<T\>

Defined in: [lib/Table.ts:12](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L12)

A Table within a Database.

## Type Parameters

• **T** *extends* [`EntryData`](../interfaces/EntryData.md)

## Constructors

### new Table()

> **new Table**\<`T`\>(`sql`, `name`): [`Table`](Table.md)\<`T`\>

Defined in: [lib/Table.ts:23](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L23)

Constructs a Table.

#### Parameters

##### sql

`Database`

The SQLite3 reference from the Database.

##### name

`string`

The name of the table.

#### Returns

[`Table`](Table.md)\<`T`\>

## Methods

### add()

> **add**(`entry`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`\>

Defined in: [lib/Table.ts:191](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L191)

Adds a new entry to the table.

#### Parameters

##### entry

`T`

The entry data to add.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`\>

A promise that resolves into the added data, or rejects if an error occurs.

***

### all()

> **all**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`[]\>

Defined in: [lib/Table.ts:70](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L70)

Gets the names of all the columns of the table.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`[]\>

All columns within the table.

***

### allEntries()

> **allEntries**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`[]\>

Defined in: [lib/Table.ts:153](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L153)

Gets all entries in the table.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`[]\>

A promise that resolves into all table entries, or rejects if an error occurs.

***

### column()

> **column**\<`K`\>(`column`): [`Column`](../../Column/classes/Column.md)\<`K`, `T`\>

Defined in: [lib/Table.ts:62](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L62)

Gets a Column instance from the table.

#### Type Parameters

• **K**

The type of data that is in the column.

#### Parameters

##### column

`string`

The name of the column.

#### Returns

[`Column`](../../Column/classes/Column.md)\<`K`, `T`\>

An instance that can do operations.

***

### create()

> **create**\<`K`\>(`column`, `type`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Column`](../../Column/classes/Column.md)\<`K`, `T`\>\>

Defined in: [lib/Table.ts:98](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L98)

Creates a new column on the table.

#### Type Parameters

• **K**

The type of data that is in the column.

#### Parameters

##### column

`string`

The name of the column.

##### type

[`DataType`](../../DatabaseTypes/type-aliases/DataType.md)

The DataType of the column.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Column`](../../Column/classes/Column.md)\<`K`, `T`\>\>

A promise that resolves into a Column instance, or rejects if an error occurs.

***

### delete()

> **delete**(`column`, `value`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Defined in: [lib/Table.ts:231](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L231)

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

Defined in: [lib/Table.ts:124](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L124)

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

Defined in: [lib/Table.ts:35](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L35)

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

> **get**(`searcher`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`[]\>

Defined in: [lib/Table.ts:170](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L170)

Gets entries from the table that are "approved" by the searcher.

#### Parameters

##### searcher

[`ColumnSearcherFunction`](../../Column/type-aliases/ColumnSearcherFunction.md)\<`T`\>

A method that verifies that an entry should be included in the result.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`[]\>

A promise that resolves into the requested table entries, or rejects if an error occurs.

***

### getName()

> **getName**(): `string`

Defined in: [lib/Table.ts:250](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L250)

Gets the Table name.

#### Returns

`string`

The name of the table.

***

### toString()

> **toString**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

Defined in: [lib/Table.ts:258](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Table.ts#L258)

Gets a string representation of the table.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

A promise that resolves into a string, or rejects if an error occurs.
