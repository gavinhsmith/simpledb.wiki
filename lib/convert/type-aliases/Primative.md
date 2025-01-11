[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/convert](../README.md) / Primative

# Type Alias: Primative\<T\>

> **Primative**\<`T`\>: `T` *extends* `"NULL"` ? `null` : `T` *extends* `"INTEGER"` \| `"REAL"` ? `number` : `T` *extends* `"CHAR(1)"` ? `boolean` : `string`

Defined in: [lib/convert.ts:26](https://github.com/gavinhsmith/simpledb/blob/77ad595925468dc33104dfc27b14f36c6b26cdfa/src/module/lib/convert.ts#L26)

Primative types that coralate to their SQLType.

## Type Parameters

• **T** *extends* [`SQLType`](SQLType.md)
