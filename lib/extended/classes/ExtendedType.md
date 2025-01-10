[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/extended](../README.md) / ExtendedType

# Class: ExtendedType

Defined in: [lib/extended.ts:10](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/extended.ts#L10)

A value that is generated/loaded when placed in the table.

## Constructors

### new ExtendedType()

> **new ExtendedType**(`set`, `get`): [`ExtendedType`](ExtendedType.md)

Defined in: [lib/extended.ts:37](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/extended.ts#L37)

#### Parameters

##### set

[`ExtendedSetFunction`](../type-aliases/ExtendedSetFunction.md)

Function that resolves into the data.

##### get

[`ExtendedGetFunction`](../type-aliases/ExtendedGetFunction.md)

Function that converts the database value back into the source type.

#### Returns

[`ExtendedType`](ExtendedType.md)

## Properties

### get

> **get**: [`ExtendedGetFunction`](../type-aliases/ExtendedGetFunction.md)

Defined in: [lib/extended.ts:31](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/extended.ts#L31)

Function that converts the database value back into the source type.

#### Param

The raw value returned from the database.

#### Returns

The value returned to its original state.

***

### set

> **set**: [`ExtendedSetFunction`](../type-aliases/ExtendedSetFunction.md)

Defined in: [lib/extended.ts:25](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/extended.ts#L25)

Function that resolves into the data.

#### Returns

The value that will be entered into the database.

***

### DATES

> `static` **DATES**: [`ExtendedType`](ExtendedType.md)

Defined in: [lib/extended.ts:12](https://github.com/gavinhsmith/simpledb/blob/43a44e8797a257e5c11cf534f726d956c7ed3a48/src/module/lib/extended.ts#L12)

A extended type for storing dates.
