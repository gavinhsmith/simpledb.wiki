[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/types](../README.md) / ProcessedTableEntry

# Type Alias: ProcessedTableEntry\<T\>

> **ProcessedTableEntry**\<`T`\>: `{ [Prop in keyof T]: T[Prop] extends (args: unknown[]) => unknown ? ReturnType<T[Prop]> : T[Prop] }`

Defined in: [lib/types.ts:28](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/types.ts#L28)

A table entry where all runtime items were processed to a value.

## Type Parameters

• **T** *extends* [`TableEntry`](TableEntry.md)
