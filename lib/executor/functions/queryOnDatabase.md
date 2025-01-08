[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/executor](../README.md) / queryOnDatabase

# Function: queryOnDatabase()

> **queryOnDatabase**\<`T`\>(`db`, `sql`, ...`paramaters`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`[]\>

Defined in: [lib/executor.ts:34](https://github.com/gavinhsmith/simpledb/blob/ee156c5d091507d6b0d8f8c2eac297a8c5e0b175/src/module/lib/executor.ts#L34)

Query a Database for information.

## Type Parameters

• **T**

The type of data that will be returned from the query.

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

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`[]\>

A promise contains an array of the requested data, or rejects if an error occured.
