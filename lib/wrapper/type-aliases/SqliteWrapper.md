[**@gavinhsmith/simpledb**](../../../README.md)

***

[@gavinhsmith/simpledb](../../../modules.md) / [lib/wrapper](../README.md) / SqliteWrapper

# Type Alias: SqliteWrapper

> **SqliteWrapper**: `object`

Defined in: [lib/wrapper.ts:15](https://github.com/gavinhsmith/simpledb/blob/fd435249b8fdb6dcf07f96647001696e2ad6a08f/src/module/lib/wrapper.ts#L15)

A wrapper around sqlite for clean up use.

## Type declaration

### close()

> `readonly` **close**: () => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Error`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Error) \| `null`\>

Cancel the current operation if one exists and shut down the database.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Error`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Error) \| `null`\>

A promise that always resolves when done. May contain an error in paramater, but will not reject.

### exec()

> `readonly` **exec**: (`sql`, `params`?) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

Execute a query on the database, does not return any data.

#### Parameters

##### sql

`string`

The SQL query to execute.

##### params?

[`Paramaters`](Paramaters.md)

Paramaters to inject. Uses `$name` format in SQL, so use `{ $key: replacement }`.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`void`\>

A promise that resolves when completed, or rejects if an error occurs.

### getInstance()

> `readonly` **getInstance**: () => `SQLiteDatabase`

Gets the instance of sqlite3 being used.

#### Returns

`SQLiteDatabase`

The internal instance of the sqlite3 Database.

### query()

> `readonly` **query**: \<`ResponseType`\>(`sql`, `params`?) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`ResponseType`[]\>

Execute a query on the database, returns all fetched data.

#### Type Parameters

• **ResponseType**

#### Parameters

##### sql

`string`

The SQL query to execute.

##### params?

[`Paramaters`](Paramaters.md)

Paramaters to inject. Uses `$name` format in SQL.

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`ResponseType`[]\>

A promise that resolves into the requested rows, or rejects if an error occurs.
