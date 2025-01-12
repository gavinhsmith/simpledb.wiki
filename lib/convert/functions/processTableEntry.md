[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/convert](../README.md) / processTableEntry

# Function: processTableEntry()

> **processTableEntry**\<`T`\>(`entry`): [`ProcessedTableEntry`](../../types/type-aliases/ProcessedTableEntry.md)\<`T`\>

Defined in: [lib/convert.ts:69](https://github.com/gavinhsmith/simpledb/blob/48c333a0cd0bdaa106a0ba5f1db8e40a3a51a3e9/src/module/lib/convert.ts#L69)

Process all runtime (function-based) entries.

## Type Parameters

• **T** *extends* [`TableEntry`](../../types/type-aliases/TableEntry.md)

## Parameters

### entry

`T`

The entry to process.

## Returns

[`ProcessedTableEntry`](../../types/type-aliases/ProcessedTableEntry.md)\<`T`\>

The entry with all the data loaded.
