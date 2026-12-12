# Query Builder (/docs/oxmysql/query-builder)



## Setup [#setup]

Use an oxmysql build after v2.14.4 that includes `lib/Builder.lua` and the matching `queryBuilder` server export (introduced in [oxmysql#302](https://github.com/overextended/oxmysql/pull/302) and updated in [oxmysql#303](https://github.com/overextended/oxmysql/pull/303)).

Declare `oxmysql` as a dependency in your resource's `fxmanifest.lua`:

```lua filename="fxmanifest.lua"
dependency 'oxmysql'
```

Load the builder in your server script using [cfxlua-require](https://github.com/overextended/cfxlua-require) (also bundled with [ox\_lib](../ox_lib/Require/Shared.mdx)):

```lua
local Builder = require '@oxmysql.lib.Builder'
```

<Callout type="info">
  `lib/Builder.lua` returns a module table and does not define a global `Builder`. Adding `'@oxmysql/lib/Builder.lua'` to `server_scripts` in `fxmanifest.lua` will not expose `Builder`.
</Callout>

If the resource also uses raw SQL functions such as `MySQL.query`, load `MySQL` with `local MySQL = require '@oxmysql.lib.MySQL'` or `server_script '@oxmysql/lib/MySQL.lua'`.

## Read rows [#read-rows]

Start with `Builder.table(name)`. Use dot syntax for helpers such as `Builder.op.eq` and colon syntax for methods on a builder. Each chain method returns a new immutable builder, so you can reuse a base query without mutating it.

```lua
local op = Builder.op
local activeUsers = Builder.table('users'):where(op.eq('active', true))

local recent = activeUsers
    :select('id', 'username')
    :orderBy('last_seen', 'desc')
    :limit(10)
    :get()

local user = activeUsers:where(op.eq('id', 42)):first()
```

The lookup for user `42` inherits the `active` filter and uses the default selection of all columns.

| Method                           | Behavior                                                                                                                                                                                                                                                                    |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `:select(...)`                   | Select one or more columns or expressions as separate arguments (`:select('id', 'username')`) or as a non-empty dense array (`:select({ 'id', 'username' })`). Use `:select('*')` or omit `:select()` to select all columns. Repeated calls replace the previous selection. |
| `:where(predicate)`              | Add a `Builder.op` predicate, a `Builder.raw` expression, or a string placeholder predicate such as `'id = ?'`. Repeated calls combine with `AND`.                                                                                                                          |
| `:groupBy(column, ...)`          | Group by one or more dot-separated column names. Repeated calls append columns.                                                                                                                                                                                             |
| `:orderBy(column, direction?)`   | Sort by one dot-separated column name. Use `'asc'` (default) or `'desc'`. Call again to break ties.                                                                                                                                                                         |
| `:limit(n)`                      | Return at most `n` rows. Accepts non-negative safe integers (`0` to `9007199254740991`). Repeated calls replace the previous limit.                                                                                                                                         |
| `:get(...bindings, callback?)`   | Return an array of rows, or an empty array when nothing matches. Pass positional bindings for string `:where()` predicates before the optional callback.                                                                                                                    |
| `:first(...bindings, callback?)` | Return one row or `nil`. Accepts the same positional bindings and optional callback as `:get(...)`. Caps the limit at `1` while preserving an explicit `:limit(0)`.                                                                                                         |

### Reusable lookups and positional bindings [#reusable-lookups-and-positional-bindings]

For reusable read queries, pass string comparison predicates with a single `?` to `:where()` and supply the values as separate arguments to `:get(...)` or `:first(...)` in the order those predicates were added:

```lua
local selectStash = Builder.table('ox_inventory')
    :select('data')
    :where('owner = ?')
    :where('name = ?')

local stash = selectStash:first('cid12345', 'armoury')
```

* Supported string operators are `=`, `!=`, `<>`, `>`, `>=`, `<`, `<=`, and `LIKE` (case-insensitive).
* The column must be a bare or dot-separated identifier using only letters, digits, `_`, `.`, and `$`.
* String predicates can be combined with `Builder.op` or `Builder.raw` predicates on the same read query; positional arguments only fill the `?` string predicates.
* The number of binding arguments passed to `:get(...)` or `:first(...)` must match the number of string predicates exactly.
* String `?` predicates are **read-only**: they are rejected by `:update()`, `:delete()`, and inside `op.allOf()` / `op.anyOf()`.

### Predicates [#predicates]

Use `local op = Builder.op` to access the operators below. A column can be a dot-separated identifier string (such as `'users.id'`) or a `Builder.raw` expression. Values must be strings, booleans, or finite numbers.

| Operator                                               | Meaning                                                                                              |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| `op.eq(column, value)`, `op.ne(column, value)`         | SQL `=` and `!=`.                                                                                    |
| `op.gt(column, value)`, `op.gte(column, value)`        | SQL `>` and `>=`.                                                                                    |
| `op.lt(column, value)`, `op.lte(column, value)`        | SQL `<` and `<=`.                                                                                    |
| `op.like(column, pattern)`                             | Match a SQL `LIKE` pattern string, such as `'Alex%'`.                                                |
| `op.inArray(column, values)`                           | Match any value in a dense array. An empty array matches no rows (`1 = 0`).                          |
| `op.isNull(column)`, `op.isNotNull(column)`            | Test for SQL `NULL` or a non-null value.                                                             |
| `op.allOf(predicate, ...)`, `op.anyOf(predicate, ...)` | Group one or more predicates with `AND` or `OR`, respectively. Groups can be nested up to 64 levels. |

### Expressions and aggregates [#expressions-and-aggregates]

Use `Builder.as(expression, alias)` to name a result column. It accepts a column name, a `Builder.raw` expression, or a `Builder.fn` helper. Table and column names may be dot-qualified, while `alias` must be a single unqualified identifier.

`Builder.fn.count()` counts rows (`COUNT(*)`). `Builder.fn.count(column)` counts non-null values in a column. `Builder.fn.sum(column)` and `Builder.fn.max(column)` return the sum and maximum. Each takes a column identifier string and can be selected directly or aliased with `Builder.as`.

```lua
local fn, op = Builder.fn, Builder.op

local roster = Builder.table('users')
    :select('job', Builder.as(fn.count(), 'on_duty'))
    :where(op.eq('active', true))
    :where(op.anyOf(op.eq('job', 'police'), op.eq('job', 'ambulance')))
    :groupBy('job')
    :orderBy('on_duty', 'desc')
    :get()
```

Wrap `Builder.fn.unixTimestamp(column)` in `Builder.as` when selecting a Unix timestamp; it cannot be selected unaliased or used in `:where()`.

To include a SQL fragment in `:select()`, directly in `:where()` (or `op.allOf` / `op.anyOf`), or on the column side of a `Builder.op` predicate, use `Builder.raw(sql, bindings?)`:

```lua
local user = Builder.table('users')
    :select('id', Builder.as(Builder.fn.unixTimestamp('last_seen'), 'last_seen_unix'))
    :where(Builder.raw('LOWER(??) = LOWER(?)', { 'username', 'Alex' }))
    :first()
```

Keep the SQL fragment static in your code and choose any runtime table or column names from an allowlist. Supply one binding per placeholder, in order: `?` binds a scalar value (string, boolean, or finite number) and `??` quotes a dot-separated identifier. Literal `?` characters are rejected anywhere in the raw SQL string—including inside quoted strings, backticks, or comments—so always pass text containing `?` as a bound value via `?`.

## Write rows [#write-rows]

A row is a non-empty plain Lua table keyed by **unqualified** column names (no dots). Values can be strings, booleans, finite numbers, or `Builder.NULL` to write SQL `NULL`. Assigning `nil` omits the key in Lua. Array arguments, including batches of rows, must be dense arrays (consecutive integer keys starting at `1`).

| Method                                   | Behavior                                                                                                                                                                                                                             | Result                                                                                   |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| `:insert(rowOrRows, callback?)`          | Insert one non-empty row or a non-empty dense array of rows with identical column names.                                                                                                                                             | MySQL's `insertId`. For a batch with auto-increment IDs, this is the first generated ID. |
| `:upsert(row, updateColumns, callback?)` | Insert a single row. On a primary or unique key conflict (`ON DUPLICATE KEY UPDATE`), update the listed columns using values from that row. `updateColumns` must be a non-empty dense array of unique column names present in `row`. | MySQL's `insertId`, which can be `0`.                                                    |
| `:update(values, callback?)`             | Set the given columns on matching rows. Supply at least one column.                                                                                                                                                                  | Affected row count.                                                                      |
| `:delete(callback?)`                     | Delete matching rows.                                                                                                                                                                                                                | Affected row count.                                                                      |

Start `:insert()` and `:upsert()` directly from `Builder.table(name)`—both reject `:where()` and `:allowAll()`. `:update()` and `:delete()` require `:where()` or an explicit `:allowAll()` for a table-wide operation; if you supply both, the filter still applies. `:select()`, `:groupBy()`, `:orderBy()`, and `:limit()` apply only to reads and are rejected on all mutations. `:allowAll()` is rejected on reads, inserts, and upserts.

```lua
-- users.id is an auto-increment primary key and users.identifier has a UNIQUE index.
local users = Builder.table('users')
local firstId = users:insert({
    { identifier = 'license:abc', username = 'Alex' },
    { identifier = 'license:def', username = 'Sam' },
})

local insertId = users:upsert(
    { identifier = 'license:abc', username = 'Alexandra' },
    { 'username' }
)

local updated = users:where(Builder.op.eq('id', firstId)):update({ last_seen = Builder.NULL })
local deleted = Builder.table('sessions'):where(Builder.op.eq('revoked', true)):delete()
```

## Callbacks, errors, and debugging [#callbacks-errors-and-debugging]

All six execution methods (`:get`, `:first`, `:insert`, `:upsert`, `:update`, `:delete`) execute via MySQL server-side prepared statements while preserving oxmysql's query type casting, and accept an optional final callback.

Without a callback, call the method directly in a server context that can yield—it awaits the result internally. Do not append `.await`. Use `pcall` to catch errors from an awaited query.

In callback mode, oxmysql logs execution errors by default. Add `mysql_option 'return_callback_errors'` to the consuming resource's `fxmanifest.lua` to receive execution errors as the second callback argument. Lua-side argument validation raises an error synchronously before the query runs, even when a callback is provided.

```lua
Builder.table('users'):where(Builder.op.eq('id', 42)):first(function(user, err)
    if err then
        print(err)
    elseif user then
        print(user.username)
    end
end)
```

To log compiled SQL and execution times for builder queries to the server console, add `set mysql_builder_debug true` to `server.cfg`.

## Limits and unsupported features [#limits-and-unsupported-features]

### Unsupported operations [#unsupported-operations]

Use parameterized `MySQL` functions (such as `MySQL.query.await`, `MySQL.update.await`, or `MySQL.transaction.await`) when you need any of the following:

* **JavaScript / TypeScript or non-MySQL dialects**: the builder is a Lua server-only API targeting MySQL/MariaDB.
* **Multi-table queries**: no `JOIN`, subqueries, CTEs (`WITH`), or `UNION`.
* **Additional read clauses and terminals**: no `OFFSET`, `DISTINCT`, `HAVING`, `RETURNING`, or `scalar` terminal.
* **Transactions**: builder queries cannot be executed inside `MySQL.startTransaction` or `MySQL.transaction`.
* **Advanced writes**: no batch `:upsert()` (single row only), no `ORDER BY` or `LIMIT` on `:update()` / `:delete()`, and no SQL expressions (`Builder.raw`) in write values (for example, `balance = balance + 100` or `NOW()`).
* **Additional operators and functions**: `Builder.op` does not include `NOT`, `NOT IN`, `NOT LIKE`, `BETWEEN`, or column-to-column comparisons; `Builder.fn` only provides `count`, `sum`, `max`, and `unixTimestamp`. Use `Builder.raw(...)` in `:select()` or `:where()` for other SQL functions or expressions.
* **Raw `groupBy` / `orderBy` expressions**: `:groupBy()` and `:orderBy()` only accept column identifier strings, not `Builder.raw`.

### Validation limits and constraints [#validation-limits-and-constraints]

* **Value types**: scalar values must be strings, booleans, or finite numbers—`nil`, `NaN`, `math.huge`, `-math.huge`, functions, and tables are rejected. Serialize JSON values to strings before passing them.
* **`Builder.NULL` scope**: only valid as a column value in `:insert()`, `:upsert()`, and `:update()`. It is rejected in predicates, `:get()` / `:first()` positional bindings, and `Builder.raw()` bindings (use `op.isNull` / `op.isNotNull` for `NULL` checks).
* **Identifiers**: every segment must be non-empty (not whitespace-only) and cannot contain `.`, `*`, `?`, or ASCII control characters (`0x00`–`0x1F`, `0x7F`). Dot-separated names cannot start or end with `.` or contain `..`. Aliases (`Builder.as`) and write column keys must be single unqualified names.
* **Wildcard selection**: `'*'` must be the only argument to `:select()`; mixing `'*'` with other columns or using qualified wildcards like `'users.*'` is rejected.
* **Predicate nesting**: `op.allOf` and `op.anyOf` groups can be nested at most **64 levels** deep.
* **Limit bounds**: `:limit(n)` accepts integers from `0` to `9007199254740991` (the maximum safe integer).
* **Dense arrays**: array inputs (`:select({...})`, `op.inArray`, batch `:insert`, `:upsert` update columns, `Builder.raw` bindings) must be plain tables with consecutive integer keys starting at `1` and no metatables.
* **Batch insert columns**: every row in a multi-row `:insert()` must have the exact same set of column keys. Use `Builder.NULL` instead of omitting optional columns.
* **Immutable builders**: builder instances cannot be modified in place; assigning fields or accessing unsupported methods raises an error.
