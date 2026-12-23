# Keep the index in the order the query asks for

**Mark: settled.** [Back to the overview](README.md)

## The claim

A search box shows the first 20 results, in some order. If the index is kept in that order, the
first 20 matches it meets are the answer, and it can stop. If it is not, every match has to be
found and sorted before the first one can be shown.

## An example

24 users, newest first, 8 of whom match. The query wants the 3 newest matches.

- **Index in the query's order:** read from the newest end. The third match is the eighth row.
  Stop there.
- **Index in no order:** all 24 rows are looked at, 8 matches are found and sorted, 3 are kept.

The first costs 8 rows whether the table has 24 rows or ten million. The second costs the table.

## The picture

![A page read from an index in the query's order, against one in no order](img/order.svg)

**How to read it.** Each cell is a row in the order the index keeps it. Grey cells were looked
at. Dark green cells are on the page.

## What "the order" is

Every row gets a sort key when it is indexed, made of three parts compared left to right:

1. **The ordering columns**, if the index was created with any, up to four. A column declared
   `DESC` is stored inverted, so that "highest first" is still "lowest key first".
2. **The partition's place**, which keeps the rows of one partition together
   (see [Where the rows of a page are read](08-where-rows-are-read.md)).
3. **The primary key**, in the table's own clustering order, which breaks every remaining tie.

So the order is total: any two rows compare one way, always the same way.

```sql
CREATE CUSTOM INDEX ON ks.users (name) USING 'pattern_index'
    WITH OPTIONS = {'order_by': 'registered_at DESC'};

SELECT user_id, name FROM ks.users
    WHERE name LIKE '%ali%' ORDER BY registered_at DESC LIMIT 20;
```

- An index serves a query that orders by a prefix of its columns, all as declared or all
  reversed. The reverse is the same walk from the other end.
- A range on the first ordering column (`registered_at < '2026-01-01'`) narrows the walk.
- Several indexes with different orders can sit on one column. ScyllaDB picks the one whose
  order fits the query.
- An index with no `order_by` serves a `LIKE` with no `ORDER BY`.
- An index created with `'order_by': 'unordered'` keeps no order at all, for queries that want
  any matches (see [Keep no order when the query wants none](10-no-order.md)).

## The evidence

On 10 million names, a page of 20 for a frequent two-character keyword read about **50 index
entries per query** (AWS run `9a843776`), in every order tested: no ordering column, a column
of five values, and a timestamp either way. The index held millions of entries for that keyword.

## Limits

- **An ordering column must be an integer, a date, a time or a timestamp.** Rows where it is
  null are not in the index, as a materialized view leaves out rows with a null key.
- **An ordering column may change, at a cost.** The row is taken out of the index and written
  again at its new place, as when its text changes. Example: `UPDATE users SET registered_at =
  ... WHERE id = 7` moves user 7 in the order, and setting the column to null takes the user
  out of the index. (Until 2026-12-04 such a change did not reach the index: only a change of
  the text did.)
- **A range works only on an ordering column outside the primary key.** An ordering column may
  be a clustering column, and a query may order by it, but a range on it is refused, with an
  error that names the column. Before 2026-12-23 the error said only that the query had
  "additional WHERE restrictions".
- **The order is fixed when the index is created.** A new order is a new index, and each index
  is a full copy in the index node's memory.
- **A query whose order no index has is refused**, not answered slowly.

## Code

| What | Where |
|---|---|
| The sort key | [order.rs](../../vector-store/crates/vector-store/src/pattern_index/order.rs) |
| No ordering column | vector-store `81822ed`, scylladb `807e96a6c0` |
| `order_by` | vector-store `de28280`, scylladb `31e0a6b7ee` |
| Either direction | vector-store `cf85588` |
| A change of an ordering column alone | vector-store `66cf23b` |
| A range on the first column | vector-store `5f31697`, scylladb `5b08741e7d` |
| Picking the index that fits | scylladb `74df0e358a` |
| A range on a key column refused by name | scylladb `5a57ddb6bd` |
