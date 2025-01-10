[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/convert](../README.md) / prepareEntry

# Function: prepareEntry()

> **prepareEntry**\<`T`\>(`entry`): [`SQLSafeTableEntry`](../../types/type-aliases/SQLSafeTableEntry.md)\<`T`\>

Defined in: [lib/convert.ts:110](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/convert.ts#L110)

Prepares an entry for being sent in a SQL query.

## Type Parameters

• **T** *extends* [`TableEntry`](../../types/type-aliases/TableEntry.md)

## Parameters

### entry

`T`

The entry to prepare.

## Returns

[`SQLSafeTableEntry`](../../types/type-aliases/SQLSafeTableEntry.md)\<`T`\>

An entry containing stringified values.
