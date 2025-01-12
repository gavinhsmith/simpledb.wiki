[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/types](../README.md) / RestrictedTableEntry

# Type Alias: RestrictedTableEntry\<T, K\>

> **RestrictedTableEntry**\<`T`, `K`\>: `{ [Prop in keyof T as Prop extends K ? Prop : never]: ProcessedTableEntry<T>[Prop] }`

Defined in: [lib/types.ts:12](https://github.com/gavinhsmith/simpledb/blob/48c333a0cd0bdaa106a0ba5f1db8e40a3a51a3e9/src/module/lib/types.ts#L12)

A table entry with content restricted by K. Allows all entries through if K is null. Should always be applied with a processed table entry.

## Type Parameters

• **T** *extends* [`TableEntry`](TableEntry.md)

• **K** *extends* [`TableEntryKeys`](TableEntryKeys.md)\<`T`\>
