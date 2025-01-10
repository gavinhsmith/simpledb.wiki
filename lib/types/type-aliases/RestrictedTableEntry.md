[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/types](../README.md) / RestrictedTableEntry

# Type Alias: RestrictedTableEntry\<T, K\>

> **RestrictedTableEntry**\<`T`, `K`\>: `{ [Prop in keyof T as Prop extends (K extends [] ? never : K[number]) ? Prop : never]: ProcessedTableEntry<T>[Prop] }`

Defined in: [lib/types.ts:13](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/types.ts#L13)

A table entry with content restricted by K. Allows all entries through if K is null. Should always be applied with a processed table entry.

## Type Parameters

• **T** *extends* [`TableEntry`](TableEntry.md)

• **K** *extends* [`TableEntryKeys`](TableEntryKeys.md)\<`T`\>
