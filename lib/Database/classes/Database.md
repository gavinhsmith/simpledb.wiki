[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/Database](../README.md) / Database

# Class: Database

Defined in: [lib/Database.ts:7](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Database.ts#L7)

A Simple Database.

## Constructors

### new Database()

> **new Database**(`file`, `useVerbose`): [`Database`](Database.md)

Defined in: [lib/Database.ts:18](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Database.ts#L18)

Constructs a Database.

#### Parameters

##### file

`string`

The path to the file of the database, or "memory" for an in-memory database.

##### useVerbose

`boolean` = `false`

If this database should use the verbose version of `sqlite3`, defaults to `false`.

#### Returns

[`Database`](Database.md)

## Methods

### all()

> **all**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`[]\>

Defined in: [lib/Database.ts:55](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Database.ts#L55)

Gets the names of all the tables of the database.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`[]\>

All tables within the database.

***

### close()

> **close**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Defined in: [lib/Database.ts:167](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Database.ts#L167)

Close the Database connection.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

A promise that resolves when the connection is closed.

***

### create()

> **create**\<`T`\>(`table`, `column_settings`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Table`](../../Table/classes/Table.md)\<`T`\>\>

Defined in: [lib/Database.ts:83](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Database.ts#L83)

Creates a new table on the Database.

#### Type Parameters

• **T** *extends* [`EntryData`](../../Table/interfaces/EntryData.md)

The types of data within the table.

#### Parameters

##### table

`string`

The name of the table.

##### column\_settings

[`TableColumnSettings`](../../DatabaseTypes/interfaces/TableColumnSettings.md)[]

Definitions for the table columns.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Table`](../../Table/classes/Table.md)\<`T`\>\>

A promise that resolves into a Table instance, and rejects if an error occurs.

***

### drop()

> **drop**(`table`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Defined in: [lib/Database.ts:138](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Database.ts#L138)

Drops a table from the Database.

#### Parameters

##### table

`string`

The name of the table.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

A promise that resolves when the table is dropped, and rejects if an error occurs.

***

### exists()

> **exists**(`table`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

Defined in: [lib/Database.ts:38](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Database.ts#L38)

Checks if a table exists on the Database.

#### Parameters

##### table

`string`

The name of the table.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

A promise that resolves to a boolean, or rejects if an error occurs.

***

### getSQLiteInstance()

> **getSQLiteInstance**(): `Database`

Defined in: [lib/Database.ts:159](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Database.ts#L159)

Gets the SQLite3 Database instance.

#### Returns

`Database`

The instace that the Database uses.

***

### table()

> **table**\<`T`\>(`table`): [`Table`](../../Table/classes/Table.md)\<`T`\>

Defined in: [lib/Database.ts:47](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Database.ts#L47)

Gets a refrence to a Table.

#### Type Parameters

• **T** *extends* [`EntryData`](../../Table/interfaces/EntryData.md)

#### Parameters

##### table

`string`

The name of the table.

#### Returns

[`Table`](../../Table/classes/Table.md)\<`T`\>

A Table instance to run operations with.

***

### toString()

> **toString**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

Defined in: [lib/Database.ts:183](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/Database.ts#L183)

Gets a string representation of the database.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

A promise that resolves into a string, or rejects if an error occurs.
