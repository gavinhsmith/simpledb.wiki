[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/database](../README.md) / Database

# Function: Database()

> **Database**(`file`, `config`): [`Database`](../type-aliases/Database.md)

Defined in: [lib/database.ts:14](https://github.com/gavinhsmith/simpledb/blob/48c333a0cd0bdaa106a0ba5f1db8e40a3a51a3e9/src/module/lib/database.ts#L14)

Loads a database, or creates one if it did not already exist.

## Parameters

### file

`string`

The file to hook the database into. If `memory` or `disk` uses an non-persistant database in the respective location.

### config

[`Partial`](https://www.typescriptlang.org/docs/handbook/utility-types.html#partialtype)\<[`Config`](../../config/type-aliases/Config.md)\>

Configuration options for the Database.

## Returns

[`Database`](../type-aliases/Database.md)

An instance hooked into your database.
