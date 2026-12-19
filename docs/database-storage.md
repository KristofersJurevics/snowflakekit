---
title: Storing Snowflake IDs in databases
description: Choose lossless column types, recover timestamps in SQL, and use indexes with Snowflake IDs.
---

# Storing Snowflake IDs in databases

Choose the column type for the widest ID your [layout](layouts.md) can generate.
An unsigned layout might fit a signed column today and overflow later. Keep the
layout and epoch in your application configuration or alongside the stored data
so you can decode historical IDs.

| Layout | PostgreSQL | MySQL | SQLite |
|---|---|---|---|
| Up to 63 bits (the default) | `BIGINT` | `BIGINT` | `INTEGER` |
| Unsigned 64 bits (such as `discord`) | `NUMERIC(20,0)` | `BIGINT UNSIGNED` | `TEXT`, 20 decimal digits |
| `bits96` | `NUMERIC(29,0)` | `DECIMAL(29,0)` | `TEXT`, 29 decimal digits |

For the SQLite text columns, bind the value as a zero-padded string and use binary
collation. For example, format an unsigned 64-bit ID with `f"{snowflake_id:020d}"`.
Fixed width keeps text order consistent with numeric order. SQLite's integer
storage is signed 64-bit, and a numeric column can coerce a wider decimal string
to floating point and lose precision. Avoid floating-point columns for IDs in any
database. See the [PostgreSQL](https://www.postgresql.org/docs/current/datatype-numeric.html),
[MySQL](https://dev.mysql.com/doc/refman/8.4/en/integer-types.html), and
[SQLite](https://www.sqlite.org/datatype3.html) type references.

The ORM helpers in [Integrations](integrations.md) use signed integer fields.
For a wider layout, declare your own field with the matching storage type.

## Extract the timestamp

These examples for an `events(id)` table use the default `SnowflakeConfig()`.
Its timestamp is above 22 lower bits (5 node, 5 worker, 12 sequence), each time
unit lasts 1 millisecond, and its Unix epoch in milliseconds is 1723323246031.

**PostgreSQL** with a signed `BIGINT` column:

```sql
SELECT id, to_timestamp(((id >> 22) + 1723323246031) * 0.001) AS generated_at
FROM events;
```

**MySQL** with either `BIGINT` or `BIGINT UNSIGNED` and the matching layout:

```sql
SET time_zone = '+00:00';
SELECT id, FROM_UNIXTIME(((id >> 22) + 1723323246031) * 0.001) AS generated_at
FROM events;
```

Both expressions give `2024-08-12 07:11:42.820` in UTC for ID `517815303929861`.
PostgreSQL displays the result in the session time zone. MySQL's
[`FROM_UNIXTIME()`](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html#function_from-unixtime)
uses the session time zone and has a platform-dependent upper limit.

For another time-first layout, shift by the number of bits below the timestamp,
multiply the remaining time units by the layout's milliseconds per unit, and
add its epoch. For a PostgreSQL `NUMERIC` column, replace the shift with
`div(id, 4194304)` for a 22-bit shift, keeping the arithmetic exact before converting
the result to a timestamp. For `bits96` in MySQL or decimal text in SQLite, decode in
Python with the original config; the SQL shifts above are for 64-bit integers.

## Index and order IDs

With a common time-first layout and epoch, larger time units give larger IDs.
New values therefore tend to land near the high end of a B-tree index on the ID,
with better insert locality than uniformly random IDs. IDs from different
workers can arrive out of order or share a timestamp, so ordering by ID does not
guarantee the order in which rows arrived.

For frequent time-range queries, let the database use an existing index on
`id` by computing the ID bounds from the layout first and filtering the raw column.
If you frequently filter by a timestamp expression instead, consider storing the
timestamp in an indexed column.
