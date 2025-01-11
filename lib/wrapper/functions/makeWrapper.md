[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/wrapper](../README.md) / makeWrapper

# Function: makeWrapper()

> **makeWrapper**(`file`, `useVerbose`): [`SqliteWrapper`](../type-aliases/SqliteWrapper.md)

Defined in: [lib/wrapper.ts:60](https://github.com/gavinhsmith/simpledb/blob/77ad595925468dc33104dfc27b14f36c6b26cdfa/src/module/lib/wrapper.ts#L60)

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
