[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/wrapper](../README.md) / makeWrapper

# Function: makeWrapper()

> **makeWrapper**(`file`, `useVerbose`): [`SqliteWrapper`](../type-aliases/SqliteWrapper.md)

Defined in: [lib/wrapper.ts:60](https://github.com/gavinhsmith/simpledb/blob/48c333a0cd0bdaa106a0ba5f1db8e40a3a51a3e9/src/module/lib/wrapper.ts#L60)

Constructs a new SqliteWrapper.

## Parameters

### file

`string`

The file to hook the database into. If `memory` or `disk` uses an non-persistant database in the respective location.

### useVerbose

`boolean`

If the verbose version of sqlite should be used.

## Returns

[`SqliteWrapper`](../type-aliases/SqliteWrapper.md)

A usable sqlite wrapper.
