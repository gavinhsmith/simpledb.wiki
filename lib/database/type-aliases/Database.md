[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/database](../README.md) / Database

# Type Alias: Database

> **Database**: `object`

Defined in: [lib/database.ts:14](https://github.com/gavinhsmith/simpledb/blob/77ad595925468dc33104dfc27b14f36c6b26cdfa/src/module/lib/database.ts#L14)

## Type declaration

### close()

> `readonly` **close**: () => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Close the Database connection.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

A promise that resolves when the connection is closed.

### create()

> `readonly` **create**: \<`T`\>(`name`, `columns`, `primary_key`) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Table`](../../table/type-aliases/Table.md)\<`T`\>\>

Creates a new table on the Database.

#### Type Parameters

• **T** *extends* [`TableEntry`](../../types/type-aliases/TableEntry.md)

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

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Table`](../../table/type-aliases/Table.md)\<`T`\>\>

A promise that resolves into a Table instance, and rejects if an error occurs.

### drop()

> `readonly` **drop**: (`table`) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Drops a table from the Database.

#### Parameters

##### table

`string`

The name of the table.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

A promise that resolves when the table is dropped, and rejects if an error occurs.

### getSQLiteInstance()

> `readonly` **getSQLiteInstance**: () => `SQLiteDatabase`

Gets the SQLite3 instance. Mostly used for testing.

#### Returns

`SQLiteDatabase`

The instace that the Database uses.

### has()

> `readonly` **has**: (`table`) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

Checks if a table exists on the Database.

#### Parameters

##### table

`string`

The name of the table.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

A promise that resolves to a boolean, or rejects if an error occurs.

### table()

> `readonly` **table**: \<`T`\>(`name`) => [`Table`](../../table/type-aliases/Table.md)\<`T`\>

Gets a refrence to a Table.

#### Type Parameters

• **T** *extends* [`TableEntry`](../../types/type-aliases/TableEntry.md)

#### Parameters

##### name

`string`

#### Returns

[`Table`](../../table/type-aliases/Table.md)\<`T`\>

A Table instance to run operations with.

### tables()

> `readonly` **tables**: (`filter`?) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Table`](../../table/type-aliases/Table.md)\<[`TableEntry`](../../types/type-aliases/TableEntry.md)\>[]\>

Gets references to all the tables of the database.

#### Parameters

##### filter?

[`FilterFunction`](../../types/type-aliases/FilterFunction.md)\<`string`\>

A filter function that restricts the results.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Table`](../../table/type-aliases/Table.md)\<[`TableEntry`](../../types/type-aliases/TableEntry.md)\>[]\>

All tables within the database.

### toString()

> `readonly` **toString**: () => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

Gets a string representation of the database.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`string`\>

A promise that resolves into a string, or rejects if an error occurs.
