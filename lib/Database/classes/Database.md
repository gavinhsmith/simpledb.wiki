[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/database](../README.md) / Database

# Class: Database

Defined in: lib/database.ts:8

A Simple Database.

## Constructors

### new Database()

> **new Database**(`file`, `config`): [`Database`](Database.md)

Defined in: lib/database.ts:21

Constructs a Database.

#### Parameters

##### file

`string`

The path to the file of the database, or "memory" for an in-memory database.

##### config

[`Partial`](https://www.typescriptlang.org/docs/handbook/utility-types.html#partialtype)\<[`Config`](../../config/interfaces/Config.md)\> = `{}`

Config paramaters for the database.

#### Returns

[`Database`](Database.md)

## Methods

### close()

> **close**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Defined in: lib/database.ts:162

Close the Database connection.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

A promise that resolves when the connection is closed.

***

### create()

> **create**\<`T`\>(`name`, `columns`, `primary_key`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Table`](../../table/classes/Table.md)\<`T`\>\>

Defined in: lib/database.ts:89

Creates a new table on the Database.

#### Type Parameters

• **T** *extends* [`TableEntry`](../../types/type-aliases/TableEntry.md)

The types of data within the table.

#### Parameters

##### name

`string`

The name of the table.

##### columns

[`TableColumns`](../../types/type-aliases/TableColumns.md)\<`T`\>

Definitions for the table columns.

##### primary\_key

keyof `T`

The primary key for this table.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Table`](../../table/classes/Table.md)\<`T`\>\>

A promise that resolves into a Table instance, and rejects if an error occurs.

***

### drop()

> **drop**(`table`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Defined in: lib/database.ts:135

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

Defined in: lib/database.ts:38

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

Defined in: lib/database.ts:154

Gets the SQLite3 instance. Mostly used for testing.

#### Returns

`Database`

The instace that the Database uses.

***

### table()

> **table**\<`T`\>(`table`): [`Table`](../../table/classes/Table.md)\<`T`\>

Defined in: lib/database.ts:48

Gets a refrence to a Table.

#### Type Parameters

• **T** *extends* [`TableEntry`](../../types/type-aliases/TableEntry.md)

The table entry data.

#### Parameters

##### table

`string`

The name of the table.

#### Returns

[`Table`](../../table/classes/Table.md)\<`T`\>

A Table instance to run operations with.

***

### tables()

> **tables**(`filter`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Table`](../../table/classes/Table.md)\<[`TableEntry`](../../types/type-aliases/TableEntry.md)\>[]\>

Defined in: lib/database.ts:57

Gets references to all the tables of the database.

#### Parameters

##### filter

[`FilterFunction`](../../types/type-aliases/FilterFunction.md)\<`string`\> = `"ALL"`

A filter function that restricts the results.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Table`](../../table/classes/Table.md)\<[`TableEntry`](../../types/type-aliases/TableEntry.md)\>[]\>

All tables within the database.

***

### toString()

> **toString**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

Defined in: lib/database.ts:175

Gets a string representation of the database.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

A promise that resolves into a string, or rejects if an error occurs.
