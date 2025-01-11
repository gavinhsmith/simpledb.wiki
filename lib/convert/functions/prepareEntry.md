[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/convert](../README.md) / prepareEntry

# Function: prepareEntry()

> **prepareEntry**\<`T`\>(`entry`): [`SQLSafeTableEntry`](../../types/type-aliases/SQLSafeTableEntry.md)\<`T`\>

Defined in: [lib/convert.ts:113](https://github.com/gavinhsmith/simpledb/blob/fd435249b8fdb6dcf07f96647001696e2ad6a08f/src/module/lib/convert.ts#L113)

Prepares an entry for being sent in a SQL query.

## Type Parameters

• **T** *extends* [`TableEntry`](../../types/type-aliases/TableEntry.md)

## Parameters

### entry

[`ProcessedTableEntry`](../../types/type-aliases/ProcessedTableEntry.md)\<`T`\>

The entry to prepare.

## Returns

[`SQLSafeTableEntry`](../../types/type-aliases/SQLSafeTableEntry.md)\<`T`\>

An entry containing stringified values.
