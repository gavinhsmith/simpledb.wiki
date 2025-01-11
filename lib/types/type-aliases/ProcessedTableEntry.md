[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/types](../README.md) / ProcessedTableEntry

# Type Alias: ProcessedTableEntry\<T\>

> **ProcessedTableEntry**\<`T`\>: `{ [Prop in keyof T]: T[Prop] extends (args: unknown[]) => unknown ? ReturnType<T[Prop]> : T[Prop] }`

Defined in: [lib/types.ts:27](https://github.com/gavinhsmith/simpledb/blob/fd435249b8fdb6dcf07f96647001696e2ad6a08f/src/module/lib/types.ts#L27)

A table entry where all runtime items were processed to a value.

## Type Parameters

• **T** *extends* [`TableEntry`](TableEntry.md)
