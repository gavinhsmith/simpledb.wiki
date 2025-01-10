[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/wrapper](../README.md) / default

# Class: default

Defined in: [lib/wrapper.ts:7](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/wrapper.ts#L7)

A wrapper around sqlite for clean up use.

## Constructors

### new default()

> **new default**(`file`, `useVerbose`): [`default`](default.md)

Defined in: [lib/wrapper.ts:15](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/wrapper.ts#L15)

#### Parameters

##### file

`string`

The file to hook the database into. If `memory` or `disk` uses an non-persistant database in the respective location.

##### useVerbose

`boolean`

If the verbose version of sqlite should be used.

#### Returns

[`default`](default.md)

## Methods

### close()

> **close**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`null` \| [`Error`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Error)\>

Defined in: [lib/wrapper.ts:74](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/wrapper.ts#L74)

Cancel the current operation if one exists and shut down the database.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`null` \| [`Error`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Error)\>

A promise that resolves when done.

***

### exec()

> **exec**(`sql`, `paramaters`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Defined in: [lib/wrapper.ts:39](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/wrapper.ts#L39)

Execute a query on the database, does not return any data.

#### Parameters

##### sql

`string`

The SQL query to execute.

##### paramaters

[`Paramaters`](../type-aliases/Paramaters.md) = `{}`

Paramaters to inject. Uses `$name` format in SQL.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

A promise that resolves when completed, or rejects if an error occurs.

***

### getInstance()

> **getInstance**(): `Database`

Defined in: [lib/wrapper.ts:29](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/wrapper.ts#L29)

Gets the instance of sqlite3 we are using.

#### Returns

`Database`

An sqlite3 Database.

***

### query()

> **query**\<`T`\>(`sql`, `paramaters`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`[]\>

Defined in: [lib/wrapper.ts:58](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/wrapper.ts#L58)

Execute a query on the database, returns all fetched data.

#### Type Parameters

• **T**

The type of expected to return.

#### Parameters

##### sql

`string`

The SQL query to execute.

##### paramaters

[`Paramaters`](../type-aliases/Paramaters.md) = `{}`

Paramaters to inject. Uses `$name` format in SQL.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`[]\>

A promise that resolves into the requested rows, or rejects if an error occurs.
