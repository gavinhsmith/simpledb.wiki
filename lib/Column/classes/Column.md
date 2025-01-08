[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/Column](../README.md) / Column

# Class: Column\<T, K\>

Defined in: [lib/Column.ts:12](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Column.ts#L12)

A Column within a Table.

## Type Parameters

• **T**

The type of data in this column.

• **K** *extends* [`EntryData`](../../Table/interfaces/EntryData.md)

## Constructors

### new Column()

> **new Column**\<`T`, `K`\>(`sql`, `name`, `table`): [`Column`](Column.md)\<`T`, `K`\>

Defined in: [lib/Column.ts:26](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Column.ts#L26)

Constructs a Column.

#### Parameters

##### sql

`Database`

The SQLite3 reference from the Database.

##### name

`string`

The name of the column.

##### table

[`Table`](../../Table/classes/Table.md)\<`K`\>

The column's parent table.

#### Returns

[`Column`](Column.md)\<`T`, `K`\>

## Methods

### all()

> **all**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`[]\>

Defined in: [lib/Column.ts:75](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Column.ts#L75)

Gets all of the entries within the column.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`[]\>

All entries.

***

### exists()

> **exists**(`entry`?): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

Defined in: [lib/Column.ts:39](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Column.ts#L39)

Checks if the column/an entry exists.

#### Parameters

##### entry?

`T`

The entry to check, will check if the column exists if left blank.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

A promise that resolves to a boolean, or rejects if an error occurs.

***

### fakeFunc()

> **fakeFunc**(): `void`

Defined in: [lib/Column.ts:131](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Column.ts#L131)

#### Returns

`void`

***

### get()

> **get**(`searcher`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`[]\>

Defined in: [lib/Column.ts:99](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Column.ts#L99)

Gets all the entries in the table that the searcher method returns true with.

#### Parameters

##### searcher

[`ColumnSearcherFunction`](../type-aliases/ColumnSearcherFunction.md)\<`T`\>

A method which returns `true` if the value should be included in the response.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`[]\>

A promise that resolves into the entries requested.

***

### toString()

> **toString**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

Defined in: [lib/Column.ts:121](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Column.ts#L121)

Gets a string representation of the column.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

A promise that resolves into a string, or rejects if an error occurs.
