[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/convert](../README.md) / Primative

# Type Alias: Primative\<T\>

> **Primative**\<`T`\>: `T` *extends* `"NULL"` ? `null` : `T` *extends* `"INTEGER"` \| `"REAL"` ? `number` : `T` *extends* `"CHAR(1)"` ? `boolean` : `string`

Defined in: [lib/convert.ts:23](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/convert.ts#L23)

Primative types that coralate to their SQLType.

## Type Parameters

• **T** *extends* [`SQLType`](SQLType.md)
