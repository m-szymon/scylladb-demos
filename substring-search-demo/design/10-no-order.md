# Keep no order when the query wants none

**Mark: working.** Measured on a cluster; what a page does when its budget runs out is still
open. [Back to the overview](README.md)

## The claim

Some queries want a few matches and no particular ones: "is there any user whose name holds
this", a suggestion list, a check before a write. An index that keeps no order answers them
with the first matches it meets. Keeping no order also means nothing is ever written again to
keep it, so the index stays in fewer, larger pieces, and a keyword with few matches, which has
to look into every piece, gets cheaper.

## An example

The table has 24 users, 8 of whom match. The query wants any 3.

- **An index in some order** (see [The index in the query's order](02-the-index-in-query-order.md))
  reads from one end and stops at the third match it meets.
- **An index in no order** does the same, but the rows lie in the order they were written, and
  it walks its pieces one after another. It stops at the third match, wherever that is.

Both read a page's worth. The difference is what each costs to keep:

1. A table written in random key order. The ordered index puts each row in its place, so a
   repair writes fresh rows again in the order (see
   [Keep each piece narrow](04-narrow-pieces.md)), and the pieces are capped in size so that
   each stays narrow in the order.
2. The unordered index writes each row once, never repairs, and lets its pieces merge as large
   as the storage library merges any index.
3. A keyword that matches few rows finds nothing to stop early on, so it looks into every
   piece. On AWS the unordered index had 19 pieces where the ordered one had 80.

```sql
CREATE CUSTOM INDEX ON ks.users (name) USING 'pattern_index'
    WITH OPTIONS = {'order_by': 'unordered'};

SELECT user_id, name FROM ks.users WHERE name LIKE '%ali%' LIMIT 20;
```

## The picture

![A page from an index that keeps no order](img/no-order.svg)

**How to read it.** The cells are rows in the order they were written. Grey cells were looked
at, dark green cells are on the page. The dashed lines are where one piece ends and the next
begins.

## The rules

- **One reply.** The index answers the query's whole `LIMIT`, at most 1,000 rows, in one reply,
  with no cursor; a paged query gets it all on its first page. Rows have no place in an order,
  so there is no place a next page could start from.
- **Refused:** `ORDER BY`, a range on a column, and a paging state that would continue a query.
  ScyllaDB says so rather than answering in some order.
- **Picked last.** On a column that also has an index in table order, a `LIKE` without
  `ORDER BY` goes to that one, which pages.
- **Any table.** The ordered index needs the default partitioner and key types it can order.
  An unordered one takes any partitioner and every key type a search reply can carry.
- **Only rows the table still knows are counted.** A row deleted or moved since the index last
  refreshed its view still has an entry for a moment. The walk asks the table about each match
  before it counts it, so such a row cannot leave the page short. Before this check (found in
  review on 2026-12-23), `LIMIT 1` could come back empty while other rows matched.

## The evidence

On AWS, 10 million names, one ScyllaDB node and one index node, a table-order index and an
unordered one each built while its table loaded, the same queries against both:

| Query | Table order | Unordered |
|---|---|---|
| An eight-character keyword, every match, page of 20 | 10,819 queries/s, 99th percentile 7.6 ms | 24,098 queries/s (+123%), 3.7 ms |
| A sixteen-character keyword | 14,583 queries/s | 33,018 queries/s (+126%) |
| A thirty-two-character keyword | | +85% |
| A rare four-character keyword | | +88% |
| Short and common keywords, misses | | level to +15%: ScyllaDB reading the rows is the limit |
| Pieces after the load | 80 to 83 | 18 to 25 |
| Rows written again during a load of 5,000 new rows a second | 201,000 to 295,000 | none |

The first run (`5b8fca60`, 2026-12-17) gave +27% and +40% for the two keywords; the index then
opened each piece's list of row ids on every search. Kept open, as the ordered index keeps its
own (run `b9c2768f`, 2026-12-18), the table above. Both indexes returned the same number of rows
in every phase. Differences under about 20% between runs are noise.

Locally, 3 million rows written in random key order beside 8 searching clients: searchable in
11 s for 18 to 21 s, 7 to 24 pieces for 115 to 172, the index 174 MiB for 181 to 190, a search
at 0.51 ms for 1.5 ms at the median.

## Limits

- **What a page does when its budget runs out is open.** A search that uses up its
  [budget of time](07-a-budget.md) returns the matches found so far, and with no cursor that
  short page is the whole answer, silently. The other choices are to run to the `LIMIT`
  anyway, or to fail the query.
- **No order and no next page, by design.** A query that wants either needs an ordered index.
- **It does not spread the first pages over the shards.** With 256 clients one ScyllaDB shard
  was at 100% for both indexes, so this does not answer the hot shard of
  [Where the rows of a page are read](08-where-rows-are-read.md).

## Code

| What | Where |
|---|---|
| The unordered index, one page a query | vector-store `367d726` |
| A piece's row ids kept open | vector-store `c1a15a9` |
| Only rows the table knows counted | vector-store `e9bbec0` |
| The page matrix benchmark | vector-store `fa1392d` |
| The option, and the query in ScyllaDB | scylladb `ba3d08186c` (option), `64508eecc6` (query) |
| Engineering notes, with every run | [table-order.md](../../vector-store/docs/dev/pattern/table-order.md), "The unordered index" |
