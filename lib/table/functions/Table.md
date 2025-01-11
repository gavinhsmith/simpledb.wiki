[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/table](../README.md) / Table

# Function: Table()

> **Table**\<`TableType`\>(`wrapper`, `name`): [`Table`](../type-aliases/Table.md)\<`TableType`\>

Defined in: [lib/table.ts:105](https://github.com/gavinhsmith/simpledb/blob/77ad595925468dc33104dfc27b14f36c6b26cdfa/src/module/lib/table.ts#L105)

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
