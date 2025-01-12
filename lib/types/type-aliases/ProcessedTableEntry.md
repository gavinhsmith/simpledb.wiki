[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/types](../README.md) / ProcessedTableEntry

# Type Alias: ProcessedTableEntry\<T\>

> **ProcessedTableEntry**\<`T`\>: `{ [Prop in keyof T]: T[Prop] extends (args: unknown[]) => unknown ? ReturnType<T[Prop]> : T[Prop] }`

Defined in: [lib/types.ts:27](https://github.com/gavinhsmith/simpledb/blob/48c333a0cd0bdaa106a0ba5f1db8e40a3a51a3e9/src/module/lib/types.ts#L27)

A table entry where all runtime items were processed to a value.

## Type Parameters

• **T** *extends* [`TableEntry`](TableEntry.md)
