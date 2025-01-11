[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/convert](../README.md) / Primative

# Type Alias: Primative\<T\>

> **Primative**\<`T`\>: `T` *extends* `"NULL"` ? `null` : `T` *extends* `"INTEGER"` \| `"REAL"` ? `number` : `T` *extends* `"CHAR(1)"` ? `boolean` : `string`

Defined in: [lib/convert.ts:26](https://github.com/gavinhsmith/simpledb/blob/fd435249b8fdb6dcf07f96647001696e2ad6a08f/src/module/lib/convert.ts#L26)

Primative types that coralate to their SQLType.

## Type Parameters

• **T** *extends* [`SQLType`](SQLType.md)
