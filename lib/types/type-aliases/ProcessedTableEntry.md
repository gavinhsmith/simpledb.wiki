[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/types](../README.md) / ProcessedTableEntry

# Type Alias: ProcessedTableEntry\<T\>

> **ProcessedTableEntry**\<`T`\>: `{ [Prop in keyof T]: T[Prop] extends (args: unknown[]) => unknown ? ReturnType<T[Prop]> : T[Prop] }`

Defined in: [lib/types.ts:27](https://github.com/gavinhsmith/simpledb/blob/77ad595925468dc33104dfc27b14f36c6b26cdfa/src/module/lib/types.ts#L27)

A table entry where all runtime items were processed to a value.

## Type Parameters

• **T** *extends* [`TableEntry`](TableEntry.md)
