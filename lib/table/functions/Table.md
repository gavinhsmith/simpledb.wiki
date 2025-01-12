[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/table](../README.md) / Table

# Function: Table()

> **Table**\<`TableType`\>(`wrapper`, `name`): [`Table`](../type-aliases/Table.md)\<`TableType`\>

Defined in: [lib/table.ts:121](https://github.com/gavinhsmith/simpledb/blob/48c333a0cd0bdaa106a0ba5f1db8e40a3a51a3e9/src/module/lib/table.ts#L121)

Constructs a Table.

## Type Parameters

• **TableType** *extends* [`TableEntry`](../../types/type-aliases/TableEntry.md)

## Parameters

### wrapper

[`SqliteWrapper`](../../wrapper/type-aliases/SqliteWrapper.md)

The SQLite3 reference from the Database.

### name

`string`

The name of the table.

## Returns

[`Table`](../type-aliases/Table.md)\<`TableType`\>
