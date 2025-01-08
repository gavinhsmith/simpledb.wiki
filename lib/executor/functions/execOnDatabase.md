[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/executor](../README.md) / execOnDatabase

# Function: execOnDatabase()

> **execOnDatabase**(`db`, `sql`, ...`paramaters`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Defined in: [lib/executor.ts:10](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/executor.ts#L10)

Executes a query on a Database.

## Parameters

### db

`Database`

The SQLite database to query.

### sql

`string`

The SQL query to send.

### paramaters

...`unknown`[]

Any query paramaters to send.

## Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

A promise which resolves if successful, or rejects if an error occured.
